OFFLINE AI - phone par bina internet chalne wala chatbot
=======================================================

Kya hai ye
----------
Ek chhota AI model (Qwen2.5 0.5B Instruct, 4-bit) jo seedha tumhare
phone ke browser me chalta hai. Internet sirf PEHLI BAAR chahiye
(model download karne ke liye, ~495 MB). Uske baad flight mode me
bhi kaam karta hai - koi server, koi account, koi API key nahi.

Files
-----
index.html      - poora app (UI + AI logic), ek hi file me
sw.js           - service worker (app offline khule, iske liye)
manifest.json   - PWA info (home screen par install ke liye)
icon-192.png    - app icon
icon-512.png    - app icon (bada)
README.txt      - ye file


Phone par kaise chalao (3 tareeke)
----------------------------------
Tareeka 1 - Host karke install karo (BEST, offline pakka chalta hai)
  1. In saari files ko ek folder me rakho.
  2. Kisi bhi free static host par daal do, jaise GitHub Pages:
     - github.com par naya repo banao -> "Add file" -> "Upload files"
       -> ye saari files upload karo -> Commit.
     - Repo me Settings -> Pages -> Branch: main, folder: / (root)
       -> Save. 1-2 minute me link milega, jaise:
       https://<tumhara-naam>.github.io/offline-ai/
  3. Wahi link phone ke Chrome me kholo.
  4. Menu (3 dots) -> "Add to Home screen" / "Install app".
  5. App kholo -> "Model load karo" dabao -> ~495 MB download hoga
     (WiFi par karo, 5-15 minute).
  6. Download ke baad internet band kar ke test karo. Chalega.

Tareeka 2 - Sirf index.html (sabse aasaan, par install nahi hoga)
  index.html phone me copy karo aur Chrome me "Files" app se kholo.
  Model load hone ke baad ye bhi offline chalta hai, par home screen
  icon nahi banega aur cache har baar dobara download kar sakta hai.

Tareeka 3 - PC se serve karo (sirf testing ke liye)
  PC par is folder me:  python3 -m http.server 8000
  Phir phone se:        http://<PC-ka-IP>:8000/
  (Ye HTTPS nahi hai, isliye install/service worker nahi chalega.)


Zaroori baatein
---------------
- Chrome (Android) ka latest version chahiye. WebGPU na ho to app
  khud CPU (WASM) mode me chala jaata hai - thoda slow.
- Pehli baar model load hone me 1-3 minute lagte hain. Uske baad
  har app-open par dobara download nahi hota (browser cache).
- Phone me ~1 GB khaali storage rakho.
- 0.5B model chhota hai: chhoti baatein, summary, translation,
  simple sawaal theek karta hai. Bade logic/math questions me
  galti kar sakta hai. Jo na aaye, wo "pata nahi" bolega.
- Agar "Model load nahi hua" aaye: internet check karo, storage
  khaali karo, ya Chrome update karo. Chrome me site ka data clear
  karne se model dobara download hoga.
- Chat history sirf phone me save hoti hai (localStorage). "Clear"
  button se mit jaati hai.
- Naya model badalna ho to index.html me MODEL_ID line badlo.

Build: v1.0 - 04-12-2026
