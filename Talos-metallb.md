# External Access with MetalLB
MetalLB provides a Network Load Balancer for Talos. In a Layer 2 configuration (simplest for home labs), it responds to ARP requests for a specific range of IPs and directs traffic to your nodes.

## 1. Installation
The easiest way to install MetalLB is via the official manifest. Run this from your workstation:

```Bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.3/config/manifests/metallb-native.yaml
```
## 2. Configuration
MetalLB requires two resources: an IPAddressPool (to define the range) and an L2Advertisement (to tell it how to communicate).

Create metallb-config.yaml:

```YAML
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: primary-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.0.65-10.0.0.70  # The range you reserved in Unifi
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-adv
  namespace: metallb-system
spec:
  ipAddressPools:
  - primary-pool
```
Apply it:

```Bash
kubectl apply -f metallb-config.yaml
```
## 3. Usage: Assigning a Static IP to an App
When you deploy an app like Sonarr, you set the Service type to **_LoadBalancer_**. MetalLB will automatically grab the first available IP from your pool.

If you want to "pin" a specific IP to a service, use the loadBalancerIP annotation:

```YAML
apiVersion: v1
kind: Service
metadata:
  name: sonarr-service
  namespace: media
  annotations:
    metallb.universe.tf/loadBalancerIPs: 10.0.0.65 # Optional: Force a specific IP
spec:
  selector:
    app: sonarr
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8989
  type: LoadBalancer
```
## 4. Verification
Check that your service has received its "External IP":

```Bash
kubectl get svc -n media
```
You should see 10.0.0.65 (or similar) under the EXTERNAL-IP column. You can now visit that IP in your browser.
