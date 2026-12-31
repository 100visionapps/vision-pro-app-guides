---
id: Q12
question: "How do I export a room scan from Vision Pro to Blender or Unity?"
slug: vision-pro-room-scan-to-blender-unity
date: 2026-12-31
updated: 2026-12-31
last_checked: 2026-12-31
answer: "Scan with a Vision Pro app that exports OBJ or USDZ, then send the file to your computer. Blender imports both. For Unity, choose OBJ: it reads OBJ directly, but not USDZ. As of 2026-12-31, AR Plan 3D and Scan Export (ours) list OBJ export; in Scan Export, exporting needs a paid subscription."
our_apps:
  - {"id": "6741872212", "name": "Scan Export: 3D Room Scanner", "price": "Free", "checked": "2026-12-31"}
rivals:
  - {"id": "6479514649", "name": "AR Plan 3D: Home Measure App", "price": "Free", "checked": "2026-12-31"}
  - {"id": "6480459384", "name": "Spatial Plan", "price": "Free", "checked": "2026-12-31"}
  - {"id": "6765496275", "name": "VisionMeshCapture", "price": "$8.99", "checked": "2026-12-31"}
sources:
  - {"title": "Model file formats reference (Unity 6.7 User Manual)", "publisher": "Unity", "url": "https://docs.unity3d.com/Manual/3D-formats.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "Unity USD Importer 1.0 manual, Introduction", "publisher": "Unity", "url": "https://docs.unity3d.com/Packages/com.unity.importer.usd@1.0/manual/index.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "Universal Scene Description, Blender 5.3 Manual", "publisher": "Blender", "url": "https://docs.blender.org/manual/en/latest/files/import_export/usd.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "Wavefront OBJ, Blender 5.3 Manual", "publisher": "Blender", "url": "https://docs.blender.org/manual/en/latest/files/import_export/obj.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "STL, Blender 5.3 Manual", "publisher": "Blender", "url": "https://docs.blender.org/manual/en/latest/files/import_export/stl.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "Importing & Exporting Files, Blender 5.3 Manual", "publisher": "Blender", "url": "https://docs.blender.org/manual/en/latest/files/import_export/index.html", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "SceneReconstructionProvider", "publisher": "Apple Developer Documentation", "url": "https://developer.apple.com/documentation/arkit/scenereconstructionprovider", "date": "undated", "accessed": "2026-12-31"}
  - {"title": "App Store listings of the 5 apps (iTunes Lookup API, US storefront)", "publisher": "Apple", "url": "https://itunes.apple.com/lookup?country=us&id=6479514649,6741872212,6480459384,6765496275,6790791383", "date": "undated", "accessed": "2026-12-31"}
disclosure: "We make Scan Export: 3D Room Scanner and Rooms3d (100 Vision Apps, Adam Roszyk), marked “ours” below. The other apps are by other developers; we have no deal with them."
site_slug: vision-pro-room-scan-to-blender-unity
---

# How do I export a room scan from Vision Pro to Blender or Unity?

**Short answer:** Scan with a Vision Pro app that exports OBJ or USDZ, then send the file to your computer. Blender imports both. For Unity, choose OBJ: it reads OBJ directly, but not USDZ. As of 2026-12-31, AR Plan 3D and Scan Export (ours) list OBJ export; in Scan Export, exporting needs a paid subscription.

_Last checked 2026-12-31. Prices are US App Store prices on that day and can change._

> We make Scan Export: 3D Room Scanner and Rooms3d (100 Vision Apps, Adam Roszyk), marked “ours” below. The other apps are by other developers; we have no deal with them.

## The steps

visionOS gives apps live data about the shape of your surroundings ([Apple](https://developer.apple.com/documentation/arkit/scenereconstructionprovider)). To get that shape out as a file, you need an app that scans and exports.

1. **Scan.** Open a scanning app from the table, then walk around and look at the floor, walls and furniture.
2. **Export.** Pick OBJ if the app has it. USDZ is fine if you only need Blender.
3. **Move the file.** Send it to your computer, for example with AirDrop or Files if the app offers them.
4. **Blender:** choose File > Import, then Wavefront (.obj) or Universal Scene Description. For a USDZ file, look at the Import Textures option: it decides whether the textures inside the file are brought in ([Blender manual](https://docs.blender.org/manual/en/latest/files/import_export/usd.html)).
5. **Unity:** put the OBJ file, with its material and texture files, in your project's Assets folder. If you only have USDZ, open it in Blender first and export FBX, the format Unity recommends ([Unity manual](https://docs.unity3d.com/Manual/3D-formats.html)).

## Which format to pick

| Format | Blender | Unity |
|---|---|---|
| OBJ | Imports it | Reads it directly |
| USDZ | Imports it, with a choice for textures | Not on Unity's list of model formats. Unity has a separate USD Importer package, which its manual calls pre-release |
| DAE, DXF | Not checked | Reads both directly |
| STL | Imports it; has a scale setting | Not on Unity's list of model formats |
| PLY | Imports it | Not on Unity's list of model formats |
| FBX | Imports and exports it | Reads it directly; the format Unity recommends |

If an OBJ or STL model comes in lying on its side, check the Forward and Up axis settings in Blender's import window: Blender uses Z as up, and many other programs use Y. For USD files, Blender's manual says it turns Y-up files upright by itself. If the size is wrong, check the scale setting. Scan Export's listing says its STL files are in centimeters.

## The apps

| App | What it does | Price (US) | Input / needs | Link |
|---|---|---|---|---|
| AR Plan 3D: Home Measure App | Scans a room to measure it, and adds its doors and windows to a 3D model | Free | visionOS 1.0 or later; exports its report as PDF, USD, DXF, DAE and OBJ | [App Store](https://apps.apple.com/us/app/ar-plan-3d-home-measure-app/id6479514649) |
| Scan Export: 3D Room Scanner (ours) | Makes a 3D model of the room as you walk and look around, with a floor plan | Free | visionOS 2.0 or later; exports USDZ, OBJ with materials and textures, and STL; free to download with one full room scan included; exporting and more scans need Scan Export Pro, a yearly or monthly subscription | [App Store](https://apps.apple.com/app/id6741872212?pt=118868111&ct=100va-gh-answers&mt=8) |
| Spatial Plan | Scans a site into a 3D model for inspections, with notes and measurements | Free | visionOS 26.0 or later; the listing mentions export, but file formats are not stated; its store page shows in-app purchases (monthly and yearly plans) | [App Store](https://apps.apple.com/us/app/spatial-plan/id6480459384) |
| VisionMeshCapture | Captures the mesh inside a box you place in the room | $8.99 | visionOS 26.0 or later; exports a package with PLY, USDZ, CSV and JSON files | [App Store](https://apps.apple.com/us/app/visionmeshcapture/id6765496275) |

In alphabetical order. No ratings or rankings. "Not stated" means the App Store listing does not say. "Free" is the download price. AR Plan 3D and VisionMeshCapture show no in-app purchases on their store pages.

**Also ours:** Rooms3d (ours) scans a room, paints your own photos onto the scan and exports a textured USDZ, so it suits Blender better than Unity. It is a paid app. It is not in the table because it is on a short sale, and we don't list sale prices.

## What to expect

- In our own Scan Export, the result is a surface model of the room, not clean, separate objects, so plan on some cleanup in Blender. We did not test what the other apps' files look like.
- Color is a separate step in our apps. In Scan Export it comes from Color Capture (Beta), part of Scan Export Pro, which uses photos you take during the scan.
- Don't use it for exact measurements. The listings of Scan Export and VisionMeshCapture both say they are not certified surveying tools.

## How we picked

- We started from the 1,437 Vision Pro-only apps in our App Store count of 2026-12-14. On 2026-12-31 we read the US listings that still answered and searched them for scanning words together with export or 3D file formats. We also ran App Store searches such as "3d scanner vision pro" and "room scan usdz vision pro".
- An app is in the table if its listing says that it scans or captures the space around you on Vision Pro, that you can export the result, and it either names a 3D file format or is about scanning rooms or sites.
- Left out: SurfaceScanVisionStandard and CamouflageMeshVision, whose listings are not about scanning rooms, and name no 3D file format. RealityMesh, Magic Room and SpatialMeshHandTrack show a mesh of the room, but their listings mention no export.
- Not covered: iPhone and iPad scanning apps such as Polycam, Scaniverse and 3d Scanner App.
- We read the listings and manuals. We did not test the other developers' apps.

## Sources

- [Model file formats reference (Unity 6.7 User Manual)](https://docs.unity3d.com/Manual/3D-formats.html), Unity, undated (accessed 2026-12-31)
- [Unity USD Importer 1.0 manual, Introduction](https://docs.unity3d.com/Packages/com.unity.importer.usd@1.0/manual/index.html), Unity, undated (accessed 2026-12-31)
- [Universal Scene Description, Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/files/import_export/usd.html), Blender, undated (accessed 2026-12-31)
- [Wavefront OBJ, Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/files/import_export/obj.html), Blender, undated (accessed 2026-12-31)
- [STL, Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/files/import_export/stl.html), Blender, undated (accessed 2026-12-31)
- [Importing & Exporting Files, Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/files/import_export/index.html), Blender, undated (accessed 2026-12-31)
- [SceneReconstructionProvider](https://developer.apple.com/documentation/arkit/scenereconstructionprovider), Apple Developer Documentation, undated (accessed 2026-12-31)
- [App Store listings of the 5 apps (iTunes Lookup API, US storefront)](https://itunes.apple.com/lookup?country=us&id=6479514649,6741872212,6480459384,6765496275,6790791383), Apple, undated (accessed 2026-12-31)

---

Last checked: 2026-12-31. We make Scan Export: 3D Room Scanner and Rooms3d (100 Vision Apps, Adam Roszyk), marked “ours” below. The other apps are by other developers; we have no deal with them. Found a wrong fact or a missing app? Open an issue with a link to the listing.
