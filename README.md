# MECM Windows 11 Golden Image Build 05 — Offline OSD

**Physical device:** Lenovo IdeaPad 1 15ADA7  
**Deployment method:** Standalone USB media (Microsoft Configuration Manager)  
**Validation date:** December 30, 2026  
**Status:** Offline diagnostic deployment completed; application deployment and cosmetic customization remain open.

## Project overview

This project demonstrates how to deploy a Windows 11 operating system to physical hardware using Microsoft Configuration Manager (MECM/SCCM) standalone media. Unlike my previous virtual-machine OSD builds, Build 05 uses a physical Lenovo laptop and a bootable 32 GB USB drive.

The goal was to validate the operating system deployment workflow without requiring network access to the Configuration Manager infrastructure during imaging, including model-specific driver installation and a local administrator sign-in. I also investigated failures in the original deployment and created a separate diagnostic task sequence to isolate application installation problems without modifying the original baseline.

## Technologies and tools

| Component | Implementation |
|---|---|
| Endpoint management | Microsoft Configuration Manager (MECM/SCCM) |
| Operating system | Windows 11 Pro x64 deployment image |
| Boot environment | Windows PE, x64 |
| Target hardware | Lenovo IdeaPad 1 15ADA7 |
| Driver targeting | WMI query and model-specific driver package |
| Deployment media | Standalone ISO, approximately 14.3 GiB |
| USB preparation | Rufus, GPT, UEFI, FAT32 |
| Configuration | Workgroup and local administrator account |
| Troubleshooting | CMTrace, setup logs, PowerShell, Robocopy |

## Deployment architecture

```mermaid
flowchart TD
    A[Configuration Manager site] --> B[OS image, x64 boot image, driver package, client content]
    B --> C[Diagnostic task sequence]
    C --> D[Create standalone ISO]
    D --> E[Prepare 32 GB bootable USB]
    E --> F[Lenovo IdeaPad 1 15ADA7 boots in UEFI mode]
    F --> G[Apply Windows and model-specific drivers]
    G --> H[Set up Windows and Configuration Manager client]
    H --> I[Windows lock screen and local administrator sign-in]
    I --> J[Post-deployment checks]
```

The standalone USB carries the deployment content used by the diagnostic task sequence. The endpoint was configured for a workgroup rather than an immediate domain join. Wi-Fi was connected after the offline deployment completed.

## Implementation

1. Extracted and organized vendor drivers for the Lenovo IdeaPad 1 15ADA7, including the Realtek RTL8852BE wireless driver.
2. Imported the driver files into Configuration Manager, created a model-specific driver package and distributed its content.
3. Configured the **Apply Driver Package** task sequence step with the following model condition in `root\cimv2`:

   ```sql
   SELECT * FROM Win32_ComputerSystemProduct WHERE Version = "IdeaPad 1 15ADA7"
   ```

4. Configured offline operating system deployment with no domain join and a local administrator account.
5. Created a standalone ISO using a local staging directory on the Configuration Manager server.
6. Copied the ISO to the workstation, prepared a fresh GPT/UEFI FAT32 USB drive with Rufus and booted the Lenovo from it.
7. Retained the original task sequence and tested a diagnostic copy with two application installation steps disabled.
8. Completed the diagnostic deployment, signed in locally and connected to Wi-Fi after imaging.

## Troubleshooting and recovery

| Issue | Investigation and action | Outcome |
|---|---|---|
| Driver import failed with `Not found, property = CI_ID` | Reviewed permissions and SQL compatibility; changed the lab site database compatibility level from 160 to 150. | Driver import succeeded in this lab. This is a lab-specific finding, not a universal recommendation to change production SQL settings. |
| Standalone media creation failed | Reviewed the media destination and staging path; used local server paths instead of the administrative-share notation. | ISO generation succeeded. |
| Windows setup reported an unexpected restart | Examined Windows setup and application-control evidence; reinstalled Windows 11 on the Lenovo and switched it out of S mode before retesting. | The next OSD attempt advanced past the earlier failure. The precise causal relationship was not conclusively established. |
| Application installation failed with `0x80070005` | Duplicated the original task sequence, disabled both application steps and regenerated standalone media. | The diagnostic deployment completed. The original application failure has not been fully root-caused. |
| ISO copy failed with access denied and SMB error 1219 | Identified an active connection to the server using conflicting credentials; cleared the existing session and authenticated using an authorized account. | ISO transfer completed without changing server share permissions. |

## Deployment evidence

These are original photographs from the actual physical-device diagnostic deployment. They are not AI-generated screenshots. Progress screens show the named actions in progress; they do not independently establish final success of each component.

### 1. Apply operating system

![Configuration Manager applying the operating system from standalone media](screenshots/Build05_Deployment_01_Apply_Operating_System.webp)

### 2. Apply Lenovo model-specific drivers

![Task sequence applying Lenovo IdeaPad 1 15ADA7 drivers](screenshots/Build05_Deployment_02_Apply_Lenovo_Drivers.webp)

### 3. Set up Windows and Configuration Manager

![Configuration Manager client agent installation in progress](screenshots/Build05_Deployment_03_Setup_Windows_ConfigMgr.webp)

### 4. Physical Lenovo booted into Windows

![Physical Lenovo laptop displaying the Windows lock screen after deployment](screenshots/Build05_Deployment_04_Lenovo_Windows_Lock_Screen.webp)

### 5. Post-deployment installed-program baseline

![Programs and Features following the diagnostic deployment](screenshots/Build05_Deployment_05_Post_Deployment_Programs_and_Features.webp)

The application inventory reflects the diagnostic build with the two corporate application steps intentionally disabled.

## Validation results

| Validation item | Result |
|---|---|
| Bootable standalone USB | Passed |
| Windows 11 offline diagnostic deployment | Passed |
| Local administrator sign-in | Passed (observed during hands-on testing) |
| Wi-Fi connectivity after deployment | Passed (observed during hands-on testing) |
| Model-specific driver step | Executed; complete Device Manager audit pending |
| Configuration Manager client | Setup step observed; service and site assignment not independently validated |
| Corporate applications | Intentionally disabled for diagnosis; installation remains open |
| Corporate desktop wallpaper | Did not display; customization remains open |
| Windows first-sign-in welcome experience | Appeared; suppression remains open |

## Key lessons learned

- Test offline deployment on physical devices as well as virtual machines; hardware-specific drivers and device state can affect the result.
- Preserve a working task sequence and use diagnostic copies to isolate failing steps.
- Validate the base operating system before adding complexity. A successful base deployment is not the same as a fully validated production image.
- Distinguish share authentication issues, file-system issues, driver import failures and OS setup errors by collecting evidence before making changes.
- Copying a branding image to a local folder does not automatically apply it as the desktop wallpaper. Local policy or another supported configuration mechanism must enforce the intended appearance where appropriate.
- Document unverified items and open defects rather than presenting a diagnostic workaround as a complete resolution.

## Next steps

- Verify the Configuration Manager client service, site assignment and relevant logs.
- Review Device Manager for unknown devices and confirm the installed Windows edition and version.
- Investigate the application installation failure and validate reintroduced application steps separately.
- Validate corporate wallpaper enforcement and first-sign-in experience configuration.

## Portfolio

**Demarko Little** — Microsoft Infrastructure and Endpoint Management  
[DemarkoCloud](https://demarkocloud-site.pages.dev)

This is a personal lab project. No production systems, government data, credentials or installation media are included in this repository.
