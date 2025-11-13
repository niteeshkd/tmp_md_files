## Enabling SNP CoCo with OCP 4.16 (SNO Cluster) on Bare Metal

### 1) Enable SEV-SNP on the Host

If SEV-SNP is not enabled on the host, update the [BIOS settings](https://github.com/AMDESE/AMDSEV/tree/snp-latest#prepare-host) (according to vendor instructions) and install/upgrade the [SEV-SNP firmware](https://github.com/AMDESE/AMDSEV/tree/snp-latest?tab=readme-ov-file#upgrade-sev-firmware).  

### 2)	Install OCP (OpenShift Container Platform) 4.16 on the Host
Login to [Red Hat Hybrid Console](https://console.redhat.com/) and create OCP SNO (Single Node OpenShift) cluster (with OpenShift 4.16) on x86 Bare Metal using the Assisted Installer. Do the following from a machine with access to the cluster.  

### 3)	Install Confidential Compute Attestation (Trustee) Operator

#### 1. Install the trustee operator
```
$ git clone https://github.com/bpradipt/coco-install
$ cd coco-install/misc/trustee-operator-install
$ ./install.sh
```

Get the Trustee information which will be used while installing OSC operator.
```
$ TRUSTEE_HOST=$(oc get svc -n trustee-operator-system kbs-service -o jsonpath={.spec.clusterIP})
$ TRUSTEE_PORT=$(oc get svc -n trustee-operator-system kbs-service -o jsonpath="{.spec.ports[0].targetPort}")
$ echo $TRUSTEE_HOST:$TRUSTEE_PORT
```

#### 2.	[Optional] Update the trustee image with the image which includes the [patch](https://github.com/cclaudio/trustee/tree/vcek-fetch-0.10.1) to download vcek certificates needed during SNP attestation.
```
$ oc get csv -n trustee-operator-system
NAME                      DISPLAY                            VERSION   REPLACES   PHASE
trustee-operator.v0.1.0   confidential compute attestation   0.1.0                Succeeded

$ oc edit csv -n trustee-operator-system trustee-operator.v0.1.0
$ oc -n trustee-operator-system describe deployment/trustee-deployment | grep -i image
    Image:           quay.io/niteesh/kbs-snp-vcek:v0.10.1
```
**Note:** The [patch](https://github.com/cclaudio/trustee/tree/vcek-fetch-0.10.1) downloads VCEK only for AMD Milan processors and therefore the attestation will work only for the nodes with AMD Milan processors.

### 4)	Install OSC (OpenShift Sandboxed Containers) operator with SNP Capable RHCOS layered image

#### 1. [Optional] Build SNP Capable RHCOS layered image
```
$ cd ../rhcos-layer
```
* Update the file `snp/Containerfile` if needed. It includes the following. 
  * Installation of kernel and qemu-kvm package supporting creation and attestation of SNP CoCo.
  * Installation of the kata-containers package including the following.
    *  Kata Shim modified with [Ryan’s fix](https://github.com/ryansavino/kata-containers/tree/rhel95-snp-testing).
    *  Initrd with [OpenShift [test] pause container](http://quay.io/bpradipt/okd-pause) .
    *  Kata SNP config file pointing to the right `qemu`, `initrd` and `ovmf`.
* Build the image as suggested at [Creating RHCOS Layer page](https://github.com/bpradipt/coco-install/tree/main/misc/rhcos-layer) and push it to a repository.

#### 2. Install the OSC operator 
```
$ cd ../../baremetal-coco
```
* If you want to use your own SNP Capable RHCOS layered image, update the value of `osImageURL` in the file `layeredimage-cm-snp.yaml` to point to your image. 
```
$ export TRUSTEE_URL="http://$TRUSTEE_HOST:$TRUSTEE_PORT"
$ export CMD_TIMEOUT=1200
$ ./install.sh -t snp 
```
* Verify the state of the MCP (Machine Config Pools) and the presence of `kata-snp` runtimeclass.
```
$ oc get mcp master
$ oc get runtimeclass
NAME       HANDLER    AGE
kata       kata       38m
kata-snp   kata-snp   28m
```
**Note:** If MCP state is `UPDATING` or `kata-snp` runtimeclass is not present, re-run `./intsall.sh -t snp`.

### 5)	Verify creation and attestation of SNP CoCo  
* Use the `verification-pod.yaml` file (mentioned in the [attestation process section of OSC 1.7 document](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.7/html/user_guide/deploying-on-azure#verifying-attestation-process_azure-cc)) with slight change. Modify this file to change the value of `runtimeClassName` to `kata-snp` and remove annotations.

* Create the pod and wait till it starts running.
```
$ cat verification-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ocp-cc-pod
  labels:
    app: ocp-cc-pod
spec:
  runtimeClassName: kata-snp
  containers:
    - name: skr-openshift
      image: registry.access.redhat.com/ubi9/ubi:9.3
      command:
        - sleep
        - "36000"
      securityContext:
        privileged: false
        seccompProfile:
          type: RuntimeDefault

$ oc apply -f verification-pod.yaml
$ oc get pods
NAME         READY   STATUS    RESTARTS   AGE
ocp-cc-pod   1/1     Running   0          78s
```

* Access the pod and verify the SNP guest & its attestation.
```
$ oc exec -it ocp-cc-pod -- bash
# dmesg | grep -i -e sev -e snp
[    0.050945] Memory Encryption Features active: AMD SEV SEV-ES SEV-SNP
[    0.163345] SEV: APIC: wakeup_secondary_cpu() replaced with wakeup_cpu_via_vmgexit()
[    0.168487] SEV: Using SNP CPUID table, 29 entries present.
[    0.221696] SEV: SNP guest platform device initialized.
[    1.291138] sev-guest sev-guest: Initialized SEV guest driver (using vmpck_id 0)

# curl http://127.0.0.1:8006/cdh/resource/default/kbsres1/key1
```
**Note:** The above curl should return the secret (i.e. res1val1).