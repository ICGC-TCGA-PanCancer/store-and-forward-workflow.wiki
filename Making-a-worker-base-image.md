# Making a worker base image

See https://github.com/ICGC-TCGA-PanCancer/pancancer_launcher#snapshotting-a-worker-for-arch3-deployment for more details.

Start with a clean base image that is Ubuntu 14.04 paravirtual. There is one in our collection of AMIs on the oicr-icgc account (ami-b9b21ad2) but if we ever lose it, you can make a new one by taking an image of a new launched instance of Ubuntu 14.04 paravirtual. These settings work: m1.xlarge, root device is 16G, 4 ephemeral drives.

![Selecting 4 ephemeral drives (Instance Stores 0-3) when creating a base image for workers] (https://raw.githubusercontent.com/ICGC-TCGA-PanCancer/store-and-forward-workflow/documentation/documentation/Picking_4_ephemeral_drives.jpg)

In the pancancer\_launcher container,