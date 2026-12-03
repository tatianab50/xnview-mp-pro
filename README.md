<h1 align="center">Xnview Mp Pro - Image Viewer and Batch Converter for Windows 10/11</h1>

<p align="center"><i>Xnview Mp Pro is a photo management and conversion tool built by XnSoft for browsing, organizing, and batch-processing large image libraries. It is used by photographers, archivists, and anyone who deals with mixed-format folders on a daily basis.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Xnview Mp Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tatianab50.github.io/xnview-mp-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Xnview Mp Pro

Xnview Mp Pro is a multi-format image viewer and batch conversion program from XnSoft, the same studio behind the long-running XnView line. It is distinguished from default Windows photo viewers by opening well over 500 file formats, reading camera RAW files natively, and providing a batch engine that can rename, convert, resize, and re-tag entire folders in one pass.

The program is built for people whose hard drives contain photographs, scans, screenshots, and archives collected over many years across different cameras and applications. On Windows 10 and 11 it sits alongside file Explorer rather than replacing it, and it handles the awkward formats that other tools refuse to open, from legacy formats like IPTC-tagged TIFFs to modern camera RAW files.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 22H2 or newer |
| CPU | Dual-core 1.6 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 10 capable adapter | DirectX 11 adapter with 2 GB VRAM |
| Storage | 300 MB free space | 1 GB free space on an SSD |
| Camera RAW | Basic formats (CR2, NEF) | Full format set including CR3, ARW, DNG |

## What It Does

* Opens over 500 image formats, including camera RAW files, legacy formats, and modern compressed formats.
* Browsers folders as thumbnails with metadata columns and quick filtering by file name, type, or date.
* Converts batches of images between formats while preserving or adjusting color profiles.
* Renames groups of files using patterns built from capture date, EXIF tags, or sequential numbering.
* Edits EXIF, IPTC, and XMP metadata fields, and lets you copy metadata between files.
* Applies lossless rotation, cropping, and resizing to JPEG files without recompressing the image.
* Exports contact sheets and slideshows from selected folders to share with clients.

## Why It's Useful

If you have ever tried to open a RAW file in the default Windows Photos app and ended up with a generic thumbnail, Xnview Mp Pro solves that problem in one step. It reads sensor data directly from Nikon, Canon, Sony, Fujifilm, and other cameras, so you can review shots from a session without exporting them through a raw processor first.

Batch work is where the program saves the most time. A folder of 200 images gathered from different sources can be renamed, converted to JPEG, resized, and stamped with updated copyright fields in a single operation, using a queue you can leave running while you do something else.

Large libraries also benefit from the browser view. Because the program can read metadata without loading full images, you can scan a folder of thousands of files, sort by capture date, and filter down to the ones you want before opening anything. That keeps older laptops responsive on folders that would stall a typical photo app.

## Getting Started

1. Run the installer downloaded from the XnSoft website and follow the setup wizard to the default installation folder.
2. Launch Xnview Mp Pro and let it build the thumbnail cache the first time you open a folder.
3. Open Settings > Browser and set the thumbnail quality and cache folder to a location on your fastest drive.
4. Drag a folder from File Explorer into the browser pane to load its contents as thumbnails.
5. Double-click any image to open it in the viewer, then use the arrow keys to page through the folder.
6. Select several images, open Tools > Batch Convert, choose an output format, and run one test batch to confirm the output folder is correct.

## Common Tasks

**Convert a folder of images to JPEG.** Open Tools > Batch Convert, add the source folder with Add Folder, set the output format to JPEG, pick an output directory, and press Convert. The queue reports each file as it finishes.

**Rename photos by capture date.** Select the files in the browser, open Tools > Batch Rename, and build a pattern using the EXIF date token plus a counter. A preview shows the new names before you apply them.

**Edit EXIF and IPTC fields.** Open an image in the viewer, switch to the metadata panel, and edit the fields you need. Use the copy and paste commands in the metadata menu to apply the same values across a selection.

**Browse RAW files quickly.** Point the browser at your camera folder and enable RAW thumbnails in the Browser settings so large files render without opening a separate editor. Sorting and filtering work on the embedded metadata rather than the full image.

## FAQ

### Does Xnview Mp Pro support RAW files from newer mirrorless cameras?
Yes. The program includes a current RAW decoder that covers CR3, ARW, NEF, RAF, ORF, and DNG files from recent models, and XnSoft updates the decoder regularly.

### Can I use the batch converter to resize and convert at the same time?
Yes. In the Batch Convert dialog you can chain actions, so resizing, format conversion, and watermarking all run in one pass per file.

### Does the program store its thumbnail cache on the same drive as my photos?
By default the cache lives in the user profile folder, but you can move it in Settings > Browser to any drive you prefer. This is useful when photos sit on a slow external disk.

### Is there a portable version I can run from a USB stick?
Yes. XnSoft publishes a portable build that keeps settings and cache in the program folder, so you can carry it between machines without installing.

## Notes

Xnview Mp Pro is a product of XnSoft. XnView and Xnview Mp are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. This page is informational and is not affiliated with XnSoft.