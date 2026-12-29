# One HTML file can be a film

**An interactive 3D film and a playable history of AI, in a single HTML file that works offline.**

[![A golden face turning into butterflies, a growing tree, a cat, a sphere: moments from the film](docs/preview.gif)](https://nexrecon.github.io/one-file-film/)

<h2 align="center"><a href="https://nexrecon.github.io/one-file-film/">▶&nbsp;Watch it live</a></h2>

Few people know that a single HTML file can be a film, a lesson or a
gift. It opens with one click. No app. No install.
This film is one file: 3D, voice, music and interaction.
Open it, download it, look inside, and make your own.

# ملف HTML واحد يمكن أن يكون فلمًا
القليل يعرف أن ملف HTML واحدًا يمكن أن يكون فلمًا أو درسًا أو هدية.
يفتح بضغطة، بلا تطبيق ولا تثبيت.
هذا الفلم ملف واحد: ثلاثي الأبعاد وصوت وموسيقى وتفاعل.
افتحه، حمّله، انظر إلى داخله، واصنع فلمك.

## ما الذي يستخدمه هذا الفلم فعلًا
كل ما يلي موجود في كود `docs/index.html`، بلا مكتبات خارجية.

**الصورة**
- الرسم ثلاثي الأبعاد بواسطة `WebGL 2`: بطاقة الرسوم ترسم 65,536 شظية ذهبية في كل إطار.
- برامج تظليل صغيرة بلغة `GLSL ES 3.00` تحسب الضوء والظل والضباب والتوهج.
- رسم آلاف النسخ دفعة واحدة (`drawArraysInstanced`) بدل رسم كل شظية وحدها.
- ضوء بمدى واسع بفضل صور بأرقام عشرية (`EXT_color_buffer_float` و`RGBA16F`).
- حواف ناعمة بالتنعيم متعدد العينات (`renderbufferStorageMultisample` و`blitFramebuffer`).
- عدة صور تُرسم في مرور واحد (`drawBuffers`).
- الكلمات والرسالة تُكتب أولًا على لوحة ثنائية الأبعاد (`Canvas 2D` و`fillText`) ثم تتحول إلى شظايا.
- لوحة خارج الشاشة (`OffscreenCanvas`) لرسم حروف الجملة في محطة 2017.
- قياس سرعة الجهاز بانتظار بطاقة الرسوم (`readPixels`) لتخفيف التفاصيل على الأجهزة الضعيفة.
- رسالة هادئة بدل صفحة معطلة إذا توقفت بطاقة الرسوم (`webglcontextlost`).

**الصوت**
- كل الصوت يمر عبر `Web Audio API` (`AudioContext`).
- الموسيقى والمؤثرات تُصنع بالكود من مذبذبات ومرشحات (`OscillatorNode` و`BiquadFilterNode`).
- صدى القاعة يُحسب بالكود (`ConvolverNode`)، ومعه ضاغط وتشبّع ناعم (`DynamicsCompressorNode` و`WaveShaperNode`).
- توزيع الصوت بين اليمين واليسار (`StereoPannerNode`).
- مزج موسيقى الفلم كاملة قبل التشغيل، أسرع من الوقت الحقيقي (`OfflineAudioContext`).
- صوت جارفيس ملفات MP3 داخل الصفحة تُفك عند الحاجة (`decodeAudioData`).
- ارتفاع الصوت وانخفاضه بدقة جزء من الثانية (`setValueAtTime` و`linearRampToValueAtTime`).

**الذكاء الاصطناعي والبيانات**
- الشبكات العصبية تعمل في خيط خلفي (`Web Worker`) يُنشأ من نص داخل الصفحة (`Blob` و`URL.createObjectURL`)، فلا تتجمد الصورة.
- النماذج مكتوبة بجافاسكربت عادي: محوِّل صغير، وشبكة LeNet، وشبكة U-Net للانتشار.
- أوزان النماذج والأصوات والخطوط محفوظة نصًا مرمّزًا داخل الملف (`base64` و`data:` و`atob`).
- قراءة الأرقام من البيانات المرمّزة (`Float32Array` و`DataView` و`TextDecoder`).
- الخطوط مضمّنة (`@font-face` بصيغة `woff2`)، وخطّا الآلة الكاتبة والعربية يُحمَّلان عند الحاجة فقط (`FontFace`).

**التحكم والصفحة**
- الفأرة واللمس بنوع واحد من الأحداث (`Pointer Events`)، ولوحة المفاتيح (`keydown`).
- حلقة الرسم مع تحديث الشاشة (`requestAnimationFrame`) وقياس الوقت (`performance.now`).
- ملء الشاشة بضغطة (`Fullscreen API`).
- إيقاف الفلم عند إخفاء التبويب (`visibilitychange`).
- رابط لكل مشهد ومحطة (`history.replaceState` و`hashchange`).
- تذكُّر اللغة المختارة (`localStorage` و`URLSearchParams` و`navigator.language`).
- وضوح الصورة على الهاتف (`devicePixelRatio`)، وتصميم يناسب الشاشات الصغيرة (`@media`).
- العربية من اليمين إلى اليسار (`dir="rtl"`).
- إعلانات لقارئ الشاشة (`aria-live` و`aria-label`).
- احترام من يفضّل حركة أقل (`prefers-reduced-motion`).
- متابعة تغيّر حالة الأزرار (`MutationObserver`).

**ما لا يستخدمه**
- لا مكتبات، ولا اتصال بالإنترنت بعد فتح الصفحة، ولا `WebGPU`، ولا `WebAssembly`، ولا خادم خاص.

---

The film is [docs/index.html](docs/index.html). Code: MIT, see [LICENSE](LICENSE). Voice, head model, fonts and data: see [CREDITS.md](CREDITS.md).
