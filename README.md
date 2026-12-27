**Moved: the website is now at https://faithdent.github.io/ (code: https://github.com/FaithDent/faithdent.github.io).**

# FaithLab tooth check

Two devices: the first one shows the picture, has all the buttons and runs the AI; the phone is the camera (QR code).
Screening aid, not a diagnosis.

- No server and no monthly cost: every file here is static. It works on GitHub Pages, a Hugging Face Static Space or any https host.
- Photos go directly between the two devices and are never uploaded to a website.
- `js/config.js`: public message services that help the two devices find each other. One working address is enough.
- `models/`: teeth (YOLO26n-seg) and caries + stage + Grad-CAM (U-Net MobileNetV3-Small).
- A change between visits counts only above 9.2 percentage points (`js/geometry.js`).

GitHub Pages: Settings -> Pages -> Deploy from a branch -> main, / (root).
