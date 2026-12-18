# Migrating from REANNZ

!!! overview "On this Page"
    - The recommended route for moving data from REANNZ to Aoraki
    - What you need set up before you start
    - Transferring REANNZ → Otago HCS, then HCS → Aoraki with Globus
    - Which Globus collection to use for each step

!!! warning "REANNZ outage, 7–14 January 2027"
    Data on REANNZ will be unavailable during their platform migration. Finish your transfers
    before **08:00 on 7 January**, or wait until service is restored.

## How Do I Move My Data from REANNZ to Aoraki?

Transfer it in two hops with [Globus](../../storage/data_transfer/globus.md):

1. **REANNZ → your Otago HCS Share**, using the external Globus node.
2. **Your Otago HCS Share → your Aoraki home or project directory**, using the internal
   Globus node.

The steps for each are [below](#step-1-set-up-globus-access). Start by checking you have
[everything you need](#what-do-i-need-before-i-start).

## What Do I Need Before I Start?

- **An Aoraki account.** If you are not an Aoraki user yet,
  [sign up for the cluster](../../getting_started/access/signup.md).
- **An Otago HCS Share.** If you do not have one, request it through the
  [HCS service page](https://www.otago.ac.nz/digital-services/services/file-storage-and-server-services/high-capacity-central-file-storage-hcs).
- **An Aoraki project directory.** For a new project storage allocation, or access to an
  existing one, complete the [Storage Request](../../storage/storage_request.md) form.
- **Globus access, for both hops.** External access (REANNZ → HCS) is requested in
  [Step 1](#step-1-set-up-globus-access); internal access (HCS → Aoraki) through
  [Globus Registration](../../storage/data_transfer/globus_registration.md).

!!! tip "Use a project directory for research data"
    Home directories have a {{ home_quota }} quota, which most REANNZ projects will exceed.
    A project directory is the right destination for research data.

## How Do I Migrate, Step by Step?

### Step 1: Set Up Globus Access

Complete the [Globus access request](https://ask.otago.ac.nz/knowledgebase/article/KA-10004749).
In the form, say that you need access to the **external Globus node** for transferring
data from REANNZ. The eResearch team will email you once your access has been configured.

### Step 2: Transfer Data from REANNZ to Your Otago HCS Share

Once your external Globus access is ready:

1. Log in to Globus (see [Using Globus](../../storage/data_transfer/globus.md#step-1-log-in-to-globus)
   if you have not used it before).
2. Select the **File Manager** tab on the left side of the page.
3. Select the **REANNZ Mahuika** collection as the source and enter the path to your
   projects directory on REANNZ. Double-check this path against the REANNZ documentation.
4. Select the **University of Otago - HCS** collection as the destination and enter the
   path to your HCS Share. It will look something like `/fs/HCS-Share/<dtn-username>`.
5. Select the files or directories you want to transfer and click **Start**.

!!! info "Use the HCS collection for external transfers"
    On the Otago side, transfers from REANNZ must use **University of Otago - HCS**, not
    University of Otago - RTIS.

Globus emails you when the transfer is complete. You can also follow its progress on the
**Activity** tab. Confirm the files have arrived before deleting any copies.

### Step 3: Transfer Data from Your HCS Share to Aoraki

This hop uses the internal Globus node, which needs its own access. If you have not used
Globus between HCS and Aoraki before, complete the
[Globus Registration](../../storage/data_transfer/globus_registration.md) form first and
wait for confirmation.

1. Log in to Globus and select **University of Otago - RTIS** as the collection for **both** the
   source and destination panels.
2. In the source panel, navigate to your Otago HCS Share.
3. In the destination panel, navigate to your Aoraki home or project directory.
4. Select the files or directories you want to transfer and click **Start**.

!!! info "Use the RTIS collection for internal transfers"
    Transfers within Otago must use **University of Otago - RTIS** on both sides, not
    University of Otago - HCS. Paths in Globus differ from the paths you see in a terminal —
    see the [path mapping table](../../storage/data_transfer/globus.md#step-3-setting-up-the-paths-for-data-transfers).

## Which Globus Collection Should I Use?

It depends on whether the transfer leaves the University or stays inside it.

Table: Globus collections for each migration step

| Transfer | Source collection | Destination collection |
| :-- | :-- | :-- |
| REANNZ → Otago HCS Share | REANNZ Mahuika | University of Otago - HCS |
| Otago HCS Share → Aoraki projects | University of Otago - RTIS | University of Otago - RTIS |
| Otago HCS Share → Aoraki home | University of Otago - RTIS | University of Otago - RTIS |

## Who Can Help If Something Goes Wrong?

Email the eResearch Solutions team at {{ support_email }}. We are happy to help you get
started or troubleshoot a transfer.

!!! related-pages "What's next?"
    - For Globus in detail, see [Using Globus](../../storage/data_transfer/globus.md)
    - For all the transfer options, see [Data Transfer](../../storage/data_transfer/data_transfer_overview.md)
    - For what each storage area is for, see [Storage Options](../../storage/storage_options.md)
    - For moving data in and out of HCS day to day, see [Sharing and Moving Data](sharing_data.md#how-do-i-move-data-to-and-from-hcs)
