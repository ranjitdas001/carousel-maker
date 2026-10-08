# 📸 Seamless Carousel Studio Pro

A powerful, mobile-first web application for creating pixel-perfect, seamless carousel posts for Instagram, LinkedIn, and other social platforms. 

Built entirely with vanilla web technologies, this tool allows creators to design complex, multi-layered panoramic layouts without relying on heavy desktop software or paid subscriptions. Everything happens directly in your browser—no server uploads, no privacy concerns, and zero lag.

## ✨ Key Features

*   📱 **Mobile-First App UI:** A sleek, dark-mode interface with bottom navigation and sliding sheets, designed to feel exactly like a native mobile editing app (inspired by apps like SCRL).
*   ✂️ **Smart Grid & Layouts:** Create horizontal carousels, vertical stacks, or complex puzzle grids (e.g., 3x3, 2x2). Instantly switch between standard social aspect ratios (1:1, 4:5, 9:16, 16:9).
*   📚 **Multi-Layer System:** Upload multiple images, reorder them, toggle visibility, or delete them using a standard layer management interface.
*   🎨 **Shapes & Cropping:** Mask layers into custom shapes (Circle, Triangle, Heart, Star) or use the free-crop tool to trim edges non-destructively.
*   👆 **Advanced Touch Gestures:** 
    *   Fluid pinch-to-zoom and two-finger panning.
    *   Smart magnetic snapping to edges and centers for perfect alignment.
*   🔭 **Cinematic Viewfinder:** The canvas dims the out-of-bounds areas while keeping them visible, making it incredibly easy to visualize how your image crosses the slice seams.
*   🚀 **Blazing Fast Performance:** Utilizes `URL.createObjectURL` for instantaneous 4K image uploads and `requestAnimationFrame` for buttery-smooth 60fps canvas rendering.
*   💾 **Flexible Exports:** 
    *   Download individual high-res slices directly to your device (auto-ordered for correct gallery sorting).
    *   Export as a compressed ZIP file.
    *   Save the full, unsliced panorama master image.

## 🛠️ Tech Stack

*   **HTML5 / CSS3:** Native CSS variables, flexbox/grid layouts, and responsive design for edge-to-edge mobile screens.
*   **Vanilla JavaScript:** Zero heavy frameworks.
*   **HTML5 Canvas API:** Handles all the complex image rendering, masking, scaling, and slicing logic.
*   **JSZip:** (Via CDN) Used to bundle slices into a single downloadable archive.

## 🔒 Privacy First

This application is **100% client-side**. Images are loaded directly into the browser's memory using object URLs and manipulated via the Canvas API. Your photos are never uploaded to any server, guaranteeing complete privacy and offline capability once the page is loaded.

## 🚀 Getting Started

Since the app relies purely on client-side web technologies, setup is instantaneous:

1. Clone or download this repository.
2. Open `seamless_carousel_studio_v2.html` in any modern web browser (Chrome, Safari, Firefox).
3. Start designing!

## 💡 How to Use

1. **Upload:** Tap the large '+' button or the center of the screen to add your first photo.
2. **Layout:** Open the **Layout** tab to set your aspect ratio (e.g., 4:5 for Instagram) and choose how many columns/rows you want.
3. **Adjust:** Use pinch-to-zoom and drag to position your image across the seam lines. 
4. **Layers & Shapes:** Add secondary images, mask them into shapes, or crop them using the **Layers** and **Shape** tabs.
5. **Export:** Tap the export icon in the top right corner and choose to download individual slices, a ZIP file, or the full master image.