+++
title = "On Poking and Prodding Kubernetes: cgroups"
date = "2026-11-02T15:30:33-05:00"

+++

- [Introduction](#introduction)
- [Kubernetes Cluster](#kubernetes-cluster)
    + [Pod Quality of Service](#pod-quality-of-service)
- [References](#references)

---

## Introduction

In the gripping articles [On Building A Cluster From Linux Primitives] and [On cgroups], I created a cluster that mimicked Kubernetes in some ways but diverted in others.  One thing that was very different was how I grouped cgroups compared to Kubernetes.

In [my demo], each node was represented as a `systemd` slice with their pods as children of those node `slice`s, represented as a `service` unit.  Conceptually, it looked like this:

```
      __ host __
     /          \
   node         node
   / \          /  \
pod   pod    pod    pod
```

And, here is that tree represented as a cgroup hierarchy:

```
/sys/fs/cgroup/
├── node0.slice
│   ├── node0-pod0.slice
│   │   └── node0-pod0.service
│   └── node0-pod1.slice
│       └── node0-pod1.service
└── node1.slice
    ├── node1-pod2.slice
    │   └── node1-pod2.service
    └── node1-pod3.slice
        └── node1-pod3.service

```

The main reason for this is that the nodes and the pods all share the host's filesystem.  Why was this?  Well, because my approach was academic and centered on creating nodes and pods using net namespaces.  Of course, within the net namespaces, processes ran within other namespaces as well, such as pid and mount.  But, the none of the nodes or workloads had their own filesystems.

This post will be focused on how Kubernetes creates cgroups and *where* they are created.  It will be interesting to see how a production-grade implementation does this rather than a limited lab cluster that was intended for learning purposes.

Let's get started.

## Kubernetes Cluster

I'm using a Kubernetes cluster that I built in a lab using the technique that I describe in my article [On Building A Kubernetes Cluster With kubeadm].  You can find the [project](https://github.com/btoll/preseed/tree/master/post-install/kubernetes) in the [preseed](https://github.com/btoll/preseed) repository.

The cluster will consist of three nodes: the control plane and two nodes to host workers.  The container runtime is [`containerd`], and the [CNI] (Container Network Interface) will be [Cilium].  Frankly, for this demo, it doesn't matter which CNI is used, as the important components are the [`kubelet`], `containerd` and [`runc`].  The `kubelet` will configure how the cgroup driver will be managed, as will `containerd`.  The cgroup driver configurations must match.  The layer that interfaces with the kernel, `runc`, will either manually manage the cluster cgroups, or it will delegate management to `systemd`.

### Pod Quality of Service

I'm going to create three simple pods.  Each one will have a different Quality of Service (QoS) class: `BestEffort`, `Burstable` and `Guaranteed`.  The location of the cgroup managed by `systemd` will depend on the class.

Let's understand what these classes are and how we can define a workload to be placed into one category or the other.

`besteffort.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: besteffort-pod
spec:
  containers:
    - name: alpine
      image: alpine:latest
      command: ["sleep", "infinity"]

```

The `BestEffort` QoS class are the first class of workloads that are evicted by the scheduler(?) when there's an OOM error.  These are pods that don't have any resource limits defines, and, as a consequence, so they can use up all of the available resources of a node and starve its neighbors (remember, containers share the same kernel).

`burstable.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: burstable-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    resources:
      limits:
        cpu: 0.5
        memory: 100Mi
      requests:
        cpu: 0.5
        memory: 50Mi
    ports:
    - containerPort: 80

```

The `Burstable` QoS class are evicted next.  They will have resource limits defined.

`guaranteed.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    resources:
      limits:
        cpu: 0.5
        memory: 100Mi
      requests:
        cpu: 0.5
        memory: 100Mi
    ports:
    - containerPort: 80

```

Finally, the `Guaranteed` QoS class are the last to be evicted.  They will have resource limits defined.

The cgroup driver for the `kubelet` and the container runtime (in my case it's `containerd`) must match.  When first researching this, I noticed that the cgroup driver for `kubelet` was `systemd`, but the cgroup driver for `containerd` was `cgroupfs`.  This meant that there was a mismatch, and the two components would be both managing the cgroups.  This is not a good scenario, and it will lead to hard to identify bugs.

Since the nodes support the `cgroup2fs` filesystem as seen below, I would expect that both the `kubelet` and the container runtime would use the `systemd` driver to manage the cgroups.

```bash
$ ssh 192.168.122.100 stat -fc %T /sys/fs/cgroup/
cgroup2fs
```

It was clear that I needed to identify what each component was defining and fix the inconsistency.

First, let's check the `kubelet`.  We'll need to get the command parameters which will tell us the location of its configuration.  Log into any node and then run the following command:

```bash
$ ps aux | ag [k]ubelet
root         735  1.5  3.5 2136916 72636 ?       Ssl  13:14   2:07 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml
$ sed -n '/cgroupDriver/p' /var/lib/kubelet/config.yaml
cgroupDriver: systemd
```

Here's another way:

```bash
$ ps -o args -p $(pidof kubelet)
COMMAND
/usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml
```

> Since each node will only have one instance of `kubelet`, using [`pidof`] is safe, as it will only return one PID.

Now, we'll need the same information from the container runtime.  But, how do we know which one has been installed on the nodes?  After, both `crio` and `containerd` are common.

There are a couple of ways to get this information.  The easiest is to use `kubectl` APIs:

```bash
$ kubectl get no -owide
NAME            STATUS   ROLES           AGE    VERSION   INTERNAL-IP       EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION                 CONTAINER-RUNTIME
control-plane   Ready    control-plane   4d4h   v1.37.2   192.168.122.100   <none>        Debian GNU/Linux 13 (trixie)   6.12.113+deb13-amd64 (amd64)   containerd://2.4.2
node1           Ready    <none>          4d4h   v1.37.2   192.168.122.101   <none>        Debian GNU/Linux 13 (trixie)   6.12.113+deb13-amd64 (amd64)   containerd://2.4.2
node2           Ready    <none>          4d4h   v1.37.2   192.168.122.102   <none>        Debian GNU/Linux 13 (trixie)   6.12.113+deb13-amd64 (amd64)   containerd://2.4.2
```

```bash
$ kubectl get no node1 -ojsonpath='{.status.nodeInfo.containerRuntimeVersion}{"\n"}'
containerd://2.4.2
```

There it is, `containerd`.  Now, we need to know what is defined in its configuration.  To find the config, let's see how `containerd` was executed:

```bash
$ ps -o args $(pidof containerd)
COMMAND
/usr/bin/containerd
```

Ok, it was called without any arguments.  By convention, the configuration can be found in `/etc/containerd/` and is usually a `toml` file:

```bash
$ ls /etc/containerd/
config.toml
```

That's fine, but since the `ps` command above told us that `containerd` was started with no arguments, we don't know if that config was parsed by the program.  Is there a default configuration, perhaps?

Yes, there is!

```bash
$ containerd config default
```

Let's compare the output with `config.toml`:

```bash
$ diff <(containerd config default) /etc/containerd/config.toml
Files /dev/fd/63 and /etc/containerd/config.toml are identical
```

I have this in my cluster configuration:

```bash
# Generate default config and enable it.
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml

systemctl restart containerd
systemctl enable containerd
```

Unlike my demo, where all of the node and pod cgroups were written to the host system on which they were created (the nodes did not have their own `rootfs`), Kubernetes will write pod cgroups to the node's `rootfs`, grouped by the QoS.

For example, a pod scheduled onto `node1` will be written to the `/sys/fs/cgroup/kubepods.slice` directory.  If there are no resource limits defined, the QoS will be `BestEffort`, and the pod cgroups will be in the `/sys/fs/cgroup/kubepods.slice/kubepods-besteffort.slice` directory.  If there are resource limits, then it will be written to `/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice`, which matches the `Burstable` QoS class.

---

I applied all three of the manifests above, and let's see how the scheduler distributed the pods:

```bash
$ for m in $(ls qos/*.yaml)
> do
> kubectl apply -f $m
> done
pod/besteffort-pod created
pod/burstable-pod created
pod/guaranteed-pod created
$ kubectl get po -owide
NAME             READY   STATUS    RESTARTS   AGE   IP           NODE    NOMINATED NODE   READINESS GATES
besteffort-pod   1/1     Running   0          31s   10.0.1.73    node1   <none>           <none>
burstable-pod    1/1     Running   0          31s   10.0.1.189   node1   <none>           <none>
guaranteed-pod   1/1     Running   0          31s   10.0.2.113   node2   <none>           <none>
```

Let's log into `node1` and check the status of the `kubepods.slice`, which is the containing `systemd` `slice` unit for all the pods, regardless of its QoS:

```bash
$ ssh 192.168.122.101
$ sudo systemctl status kubepods.slice
● kubepods.slice - libcontainer container kubepods.slice
     Loaded: loaded (/run/systemd/transient/kubepods.slice; transient)
  Transient: yes
    Drop-In: /run/systemd/transient/kubepods.slice.d
             └─50-AllowedCPUs.conf, 50-CPUWeight.conf, 50-MemoryLow.conf, 50-MemoryMax.conf, 50-MemoryMin.conf, 50-TasksMax.conf
     Active: active since Wed 2026-11-04 01:16:30 EST; 23h ago
 Invocation: 051d484d8f234f3aa6db2ac6a395db4d
         IO: 771.7M read, 34.3M written
      Tasks: 45 (limit: 15322)
     Memory: 627.1M (max: 1.9G, available: 1.3G, peak: 670.2M)
        CPU: 18min 47.773s
     CGroup: /kubepods.slice
             ├─kubepods-besteffort.slice
             │ ├─kubepods-besteffort-pod35cee56f_0bc6_4162_8c24_18b0754b87d4.slice
             │ │ ├─cri-containerd-5c3e2b97555d2915a05eab217382cfd97cda78818f5b9463fa04d79ef37405ce.scope
             │ │ │ ├─1005 /usr/bin/cilium-envoy-starter -- "-c /var/run/cilium/envoy/bootstrap-config.json" "--base-id 0" "--log-level info"
             │ │ │ └─1028 /usr/bin/cilium-envoy "-c /var/run/cilium/envoy/bootstrap-config.json" "--base-id 0" "--log-level info"
             │ │ └─cri-containerd-c8389caa57e00f5130310897b0fb466e19c0a99ddbaca133a63f93de5b097014.scope
             │ │   └─910 /pause
             │ ├─kubepods-besteffort-podbe129456_9aab_43ff_99fb_f21b3650d47a.slice
             │ │ ├─cri-containerd-0e684f3b42bd7e3f91f4974850f9676700c77b85bc50d9f36ee373bb5e24bbc1.scope
             │ │ │ └─10232 /pause
             │ │ └─cri-containerd-6142357575196aca2a84abb6a96c4cc892891eb2be9e99eb5c0c48bb7214a6ac.scope
             │ │   └─10357 sleep infinity
             │ └─kubepods-besteffort-podd4808e20_02df_42f1_8480_eeaa883cecab.slice
             │   ├─cri-containerd-3ad9091cff321ab3b09a1ee6bf3e0c52f63e4c7ff6d2b23cd482e0a40b967512.scope
             │   │ └─902 /pause
             │   └─cri-containerd-bc30e127c2c8a89de74dd7969170719a211a0f9ea3c5c6f63351a1d5142a5150.scope
             │     └─981 /usr/local/bin/kube-proxy --config=/var/lib/kube-proxy/config.conf --hostname-override=node1
             └─kubepods-burstable.slice
               ├─kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice
               │ ├─cri-containerd-1984a65ecf71eac743e6c49d202512644e7fce13ea3815d8d0d7cf70d55a4fb0.scope
               │ │ └─10305 /pause
               │ └─cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope
               │   ├─10329 "nginx: master process nginx -g daemon off;"
               │   └─10342 "nginx: worker process"
               └─kubepods-burstable-pod76f66cb1_0765_4e81_aee4_1b9de92a7eb6.slice
                 ├─cri-containerd-449063cb369a169c762cb561699901b65cc8997deb17f2f68abdfb9c00ba9aef.scope
                 │ ├─1498 cilium-agent --config-dir=/tmp/cilium/config-map
                 │ └─1696 cilium-health-responder --listen 4240 --pidfile /var/run/cilium/state/health-endpoint.pid
                 └─cri-containerd-5e02a88a1ae10705beb0d64d3182d0367f3823252dbbe2552566817c835bcfcc.scope
                   └─908 /pause

Nov 04 01:16:30 node1 systemd[1]: Created slice kubepods.slice - libcontainer container kubepods.slice.
```

As expected, the `besteffort-pod` pod has been given the `BestEffort` Quality of Service class, and its cgroup is a child of the `kube-besteffort.slice`.  The `burstable-pod` is within the `kubepods-burstable.slice` hierarchy.

If we look further into the how `systemd` is managing the `burstable-pod`, we can see that the memory and CPU resource constraints have been applied:

```bash
$ sudo systemctl status kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice
● kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice - libcontainer container kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice
     Loaded: loaded (/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice; transient)
  Transient: yes
    Drop-In: /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d
             └─50-CPUQuota.conf, 50-CPUQuotaPeriodSec.conf, 50-CPUWeight.conf, 50-MemoryMax.conf
     Active: active since Thu 2026-11-05 01:04:54 EST; 11min ago
 Invocation: b466f0b93ecb4dfa855bff2be6a21d78
         IO: 0B read, 8K written
      Tasks: 3
     Memory: 2M (max: 100M, available: 97.9M, peak: 7.8M)
        CPU: 51ms
     CGroup: /kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice
             ├─cri-containerd-1984a65ecf71eac743e6c49d202512644e7fce13ea3815d8d0d7cf70d55a4fb0.scope
             │ └─10305 /pause
             └─cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope
               ├─10329 "nginx: master process nginx -g daemon off;"
               └─10342 "nginx: worker process"

Nov 05 01:04:54 node1 systemd[1]: Created slice kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice - libcontainer container kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d>
```

Specifically:

```bash
Drop-In: /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d
         └─50-CPUQuota.conf, 50-CPUQuotaPeriodSec.conf, 50-CPUWeight.conf, 50-MemoryMax.conf
Memory: 2M (max: 100M, available: 97.9M, peak: 7.8M)
CPU: 51ms
```

The configuration files referenced by the `Drop-In` key will contain the values that have been applied to the cgroup controllers by the `systemd` cgroup driver.  The `/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d` directory was also created by the `systemd` cgroup driver in the temporary `/run` filesystem.  It also created the transient pod.

Let's take a look at contents of the files:

```bash
$ (
> cd /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d
> for file in $(ls)
> do
> echo $file
> cat $file
> echo
> done
> )
50-CPUQuota.conf
# This is a drop-in unit file extension, created via "systemctl set-property"
# or an equivalent operation. Do not edit.
[Slice]
CPUQuota=50.00%

50-CPUQuotaPeriodSec.conf
# This is a drop-in unit file extension, created via "systemctl set-property"
# or an equivalent operation. Do not edit.
[Slice]
CPUQuotaPeriodSec=100ms

50-CPUWeight.conf
# This is a drop-in unit file extension, created via "systemctl set-property"
# or an equivalent operation. Do not edit.
[Slice]
CPUWeight=20

50-MemoryMax.conf
# This is a drop-in unit file extension, created via "systemctl set-property"
# or an equivalent operation. Do not edit.
[Slice]
MemoryMax=104857600
```

Those are just a record of `systemd` did to manage the cgroup.  Now, let's get confirmation that they were applied:

```bash
$ sudo systemctl show kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice | ag CPUQuota
CPUQuotaPerSecUSec=500ms
CPUQuotaPeriodUSec=100ms
DropInPaths=/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuota.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuotaPeriodSec.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUWeight.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-MemoryMax.conf
$
$ sudo systemctl show kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice | ag CPUQuotaPeriodSec
DropInPaths=/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuota.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuotaPeriodSec.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUWeight.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-MemoryMax.conf
$
$ sudo systemctl show kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice | ag CPUWeight
CPUWeight=20
StartupCPUWeight=[not set]
DropInPaths=/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuota.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuotaPeriodSec.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUWeight.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-MemoryMax.conf
$
$ sudo systemctl show kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice | ag MemoryMax
EffectiveMemoryMax=104857600
MemoryMax=104857600
StartupMemoryMax=infinity
DropInPaths=/run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuota.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUQuotaPeriodSec.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-CPUWeight.conf /run/systemd/transient/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice.d/50-MemoryMax.conf
```

There it is, the proof is in the pudding!  Want more?  Change directory into the `scope` unit of the container itself:

```bash
cd /sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice/cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope
```

That's the one where `nginx` is running:

```bash
$ sudo systemctl status cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope
● cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope - libcontainer container a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11e>
     Loaded: loaded (/run/systemd/transient/cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope; transient)
  Transient: yes
    Drop-In: /run/systemd/transient/cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope.d
             └─50-CPUQuota.conf, 50-CPUQuotaPeriodSec.conf, 50-CPUWeight.conf, 50-DeviceAllow.conf, 50-DevicePolicy.conf, 50-MemoryLow.conf, 50-MemoryMax.conf,>
     Active: active (running) since Thu 2026-11-05 01:04:55 EST; 53min ago
 Invocation: c79da07cae594bc6ad0ccb0f73babe2b
         IO: 0B read, 8K written
      Tasks: 2 (limit: 2298)
     Memory: 1.8M (max: 100M, swap max: 0B, available: 97.9M, peak: 7.6M)
        CPU: 21ms
     CGroup: /kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod5ec88bf6_a527_4176_9f1f_46f544d83170.slice/cri-containerd-a8959d2fcd4806e7c49ad0d72>
             ├─10329 "nginx: master process nginx -g daemon off;"
             └─10342 "nginx: worker process"

Nov 05 01:04:55 node1 systemd[1]: Started cri-containerd-a8959d2fcd4806e7c49ad0d726fbfdc5f745074998d11ed3611ed94a8d9f38cd.scope - libcontainer container a8959d>
```

And, its cgroup controller values for memory and CPU:

```bash
$ cat cpu.max
50000 100000
$ cat memory.max
104857600
```

If we were to pretend that a node contained a pod of each QoS class, we'd see something like the following:

```bash
$ find /sys/fs/cgroup/kubepods.slice/ -mindepth 1 -maxdepth 1 -type d
/sys/fs/cgroup/kubepods.slice/kubepods-pode271f262_66b8_4624_9f75_a7f5472bbbc2.slice
/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice
/sys/fs/cgroup/kubepods.slice/kubepods-besteffort.slice
```

As labeled, the `BestEffort` and `Burstable` cgroups are in their respective directories, but what is the third one?  That is the pod assigned the `Guaranteed` QoS class.  Why doesn't it have a QoS-level directory like the others?

Well, this is because that particular class has the same resource requests and limits for both memory and CPU.  It won't be inheriting any value from a parent, so it only needs its own directory.

## References

- [About cgroup v2](https://kubernetes.io/docs/concepts/architecture/cgroups/)
- [The Shift to cgroup v2 in Kubernetes: What You Need to Know](https://kubernetes.io/blog/2026/10/06/kubernetes-cgroups-v2-shift/)
- [On Building A Cluster From Linux Primitives]
- [On cgroups]

[`pidof`]: https://www.man7.org/linux/man-pages/man1/pidof.1.html
[On Building A Cluster From Linux Primitives]: /2026/09/15/on-building-a-cluster-from-linux-primitives/
[On cgroups]: /2026/10/09/on-cgroups/
[my demo]: https://github.com/btoll/cluster
[On Building A Kubernetes Cluster With kubeadm]: /2026/10/25/on-building-a-kubernetes-cluster-with-kubeadm/
[`containerd`]: https://containerd.io/
[CNI]: https://www.cni.dev/
[`kubelet`]: https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/
[`runc`]: /2022/01/18/on-runc/
[Cilium]: https://cilium.io

