# Revit CameraPoints & Walkthrough Plugin — Full Product Blueprint

## 1 — Core Value Proposition
Place reusable camera points inside Revit, jump or animate between them, and run walkthroughs (including a WASD-style interactive preview) — all without exporting to another engine.

## 2 — MVP Feature List
### 1. Camera Point Placement
- Place a visible “CameraPoint” family instance.
- Stores position, look-at, FOV, name, tags.

### 2. Camera Library / Panel
- Dockable pane listing camera thumbnails and metadata.

### 3. Jump-to-Camera
- One-click: set active 3D view to the camera’s orientation & position.

### 4. Smooth Transitions
- Interpolated animation using ExternalEvent loops.

### 5. Export / Import Camera Sets
- JSON-based import/export.

### 6. Presentation Mode
- Full-screen playback of camera sequences.

### 7. Basic WASD Preview (Beta)
- Independent preview window using lightweight Direct3D renderer.

### 8. Additional Context Actions
- Add from view, snap look-at, duplicate, delete.

---

## 3 — Premium / Phase 2 Features
- Path editing with splines
- Video export (MP4)
- High-quality WASD inside Revit viewport
- Cinematic transitions
- Cloud sync
- API exposure

---

## 4 — Technical Architecture
- **Revit Add-in (C#)** with .NET Framework
- **UI**: WPF DockablePane or WebView2
- **Storage**: ExtensibleStorage + DataStorage + visible FamilyInstance
- **Animation Engine**: ExternalEvent-driven update loop
- **WASD Preview**: WPF window + Direct3D or HelixToolkit
- **Installer**: MSI or ZIP with .addin file

---

## 5 — Revit API References (Key Snippets)

### Set Camera Orientation
```csharp
ViewOrientation3D orient = new ViewOrientation3D(
    eye, 
    upDirection, 
    forwardDirection
);
view.SetOrientation(orient);
```

### Place Camera Family Instance
```csharp
FamilyInstance inst = doc.Create.NewFamilyInstance(
    location, cameraSymbol, StructuralType.NonStructural);
```

### ExtensibleStorage JSON
```csharp
Entity ent = new Entity(schema);
ent.Set("DataJson", jsonString);
inst.SetEntity(ent);
```

### Animation via ExternalEvent
```csharp
public class PlayHandler : IExternalEventHandler {
  public void Execute(UIApplication app) {
    // frame-by-frame view updates
  }
}
```

---

## 6 — Data Model (JSON)
```json
{
  "project": "ABC Tower",
  "version": "0.1",
  "cameras": [
    {
      "id": "cam-001",
      "name": "Entrance",
      "position": { "x": 23456.0, "y": 12345.0, "z": 0.0 },
      "lookAt": { "x": 23500.0, "y": 12400.0, "z": 1500.0 },
      "fov": 50.0
    }
  ]
}
```

---

## 7 — UI Layout

### Dockable Pane
- New Camera
- Add from View
- Import / Export
- Play Sequence
- List of camera thumbnails

### Sequence Editor
- Timeline-based camera arrangement
- Duration sliders
- Easing selector

### WASD Preview
- Direct3D viewport
- Keyboard/mouse controls

---

## 8 — Implementation Roadmap (8 Weeks)

**Week 1:** Camera family + storage  
**Week 2:** DockablePane UI  
**Week 3:** Jump-to-camera  
**Week 4:** Smooth transitions  
**Week 5:** Import/Export + sequences  
**Week 6:** Presentation mode  
**Week 7:** WASD preview  
**Week 8:** Packaging + demo + docs  

---

## 9 — Pricing & Licensing

### MVP Pricing
- Single seat: ₹3,999  
- 3-seat pack: ₹9,999  
- 10-seat company license: ₹29,999  

### Premium Add-on
- WASD + video export: ₹12,999  

Annual maintenance: 20% of license.

---

## 10 — Marketing Plan

### Pre-launch
- Landing page with GIF demo
- Teasers on LinkedIn

### Launch
- Share demo video
- Offer beta pricing
- DM BIM managers

### Post-launch
- Webinar: “Present Revit models without exporting”
- Collect testimonials
- Publish on Autodesk App Store

---

## 11 — Risks & Mitigation

**Performance issues:** Limit fps, use lightweight views  
**Schema versioning issues:** Include upgrade code  
**App Store delay:** Sell directly first  

---

## 12 — Final Recommendation
Build MVP → show demo → convert BIM teams → add WASD + video → scale to enterprise.

This plugin has real demand, minimal competition, and strong monetization potential.
