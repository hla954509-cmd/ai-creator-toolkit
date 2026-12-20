# ai-creator-toolkit

مكتبة شاملة ومنظمة لأدوات صناعة المحتوى: توليد الفيديو والصوت والموسيقى والصور، كتابة الاسكربت، المونتاج، بوابات الذكاء الاصطناعي مثل OmniRoute، السيراميك والتصميم ثلاثي الأبعاد، والترجمة والنشر.

> قائمة إرشادية تتغير أسعار الأدوات وشروطها باستمرار. راجع الترخيص وشروط الاستخدام الرسمية لكل أداة قبل الاستخدام التجاري، ولا تضع مفاتيح API داخل المستودع أبداً.

## بوابات وواجهات الذكاء الاصطناعي

| الأداة | الاستخدام | النوع |
|---|---|---|
| [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | بوابة ذكاء اصطناعي ذاتية الاستضافة تجمع مزوّدين ونماذج كثيرة خلف نقطة اتصال واحدة متوافقة مع OpenAI، مع تحويل تلقائي عند نفاد الحصة أو فشل مزوّد | مفتوح المصدر / محلي |
| [OpenRouter](https://openrouter.ai/) | واجهة موحّدة للوصول إلى نماذج لغوية من مزوّدين متعددين بمفتاح واحد | ويب/API |
| [LiteLLM](https://github.com/BerriAI/litellm) | بوابة وبروكسي موحّد لاستدعاء نماذج لغوية كثيرة بصيغة OpenAI | مفتوح المصدر |
| [Ollama](https://ollama.com/) | تشغيل نماذج لغوية محلياً على الجهاز | تطبيق سطح مكتب |
| [LM Studio](https://lmstudio.ai/) | تشغيل وتجربة النماذج المحلية بواجهة رسومية وخادم محلي | تطبيق سطح مكتب |
| [ChatGPT](https://chatgpt.com/) | أفكار واسكربت وبرومبتات وتحليل | ويب/API |
| [Claude](https://claude.ai/) | كتابة وتطوير قصص وحوار وتحرير | ويب/API |
| [Google AI Studio](https://aistudio.google.com/) | تجربة نماذج Gemini وبناء برومبتات | ويب/API |

### تنبيه أمان لـ OmniRoute
- شغّله محلياً واربطه بـ `127.0.0.1` فقط، وفعّل مفتاح API قبل أي تعريض على الشبكة.
- راجع شروط كل مزوّد قبل تمرير اشتراكات أو مفاتيح عبره، ولا تعتمد على الحصص المجانية في عمل إنتاجي حساس.
- استخدم متغيرات بيئة أو ملف `.env` مستثنى في `.gitignore` للمفاتيح.

## توليد الفيديو بالذكاء الاصطناعي

| الأداة | الاستخدام | النوع |
|---|---|---|
| [Runway](https://runwayml.com/) | توليد وتحريك وتحرير فيديو ومؤثرات | ويب/API |
| [Kling AI](https://klingai.com/) | توليد وتحريك مقاطع ولقطات سينمائية | ويب/API |
| [Luma Dream Machine](https://lumalabs.ai/dream-machine) | توليد مقاطع واقعية وتحولات حركة | ويب/API |
| [Pika](https://pika.art/) | تحريك فيديو من نص وصورة | ويب |
| [Sora](https://openai.com/sora/) | توليد وتحرير فيديو من نص وصورة | ويب/API |
| [Hailuo AI](https://hailuoai.com/) | توليد فيديو متحرك من نص وصورة | ويب |
| [HeyGen](https://www.heygen.com/) | أفاتار ناطق ودبلجة فيديو | ويب/API |
| [D-ID](https://www.d-id.com/) | تحويل صورة إلى شخصية ناطقة | ويب/API |
| [ComfyUI](https://github.com/comfyui/ComfyUI) | تدفقات توليد صور وفيديو متقدمة محلياً | مفتوح المصدر |
| [AnimateDiff](https://github.com/guoyww/AnimateDiff) | تحريك نماذج Stable Diffusion | مفتوح المصدر |

## توليد الصور والتصميم

| الأداة | الاستخدام | النوع |
|---|---|---|
| [Midjourney](https://www.midjourney.com/) | توليد صور فنية وإبداعية | ويب |
| [Leonardo.Ai](https://leonardo.ai/) | صور وأصول بصرية واتساق شخصيات | ويب |
| [Ideogram](https://ideogram.ai/) | صور تحتوي نصاً واضحاً | ويب |
| [Adobe Firefly](https://firefly.adobe.com/) | توليد وتعديل صور تجارياً | ويب |
| [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | توليد صور محلي قابل للتخصيص | مفتوح المصدر |
| [Canva](https://www.canva.com/) | تصميم منشورات وصور مصغرة وعروض | ويب/تطبيق |
| [Photopea](https://www.photopea.com/) | محرر صور في المتصفح | ويب |
| [GIMP](https://www.gimp.org/) | تحرير صور مفتوح المصدر | تطبيق سطح مكتب |
| [Krita](https://krita.org/) | رسم رقمي | تطبيق سطح مكتب |
| [remove.bg](https://www.remove.bg/) | إزالة خلفية الصور | ويب/API |
| [rembg](https://github.com/danielgatis/rembg) | إزالة خلفية محلياً | مفتوح المصدر |
| [Squoosh](https://squoosh.app/) | ضغط وتحويل صور | ويب |
| [ImageMagick](https://imagemagick.org/) | معالجة صور دفعات بسطر الأوامر | مفتوح المصدر |

## توليد الصوت والتعليق الصوتي

| الأداة | الاستخدام | النوع |
|---|---|---|
| [ElevenLabs](https://elevenlabs.io/) | توليد صوت واقعي واستنساخ ودبلجة | ويب/API |
| [Piper](https://github.com/rhasspy/piper) | تحويل نص إلى كلام محلي سريع | مفتوح المصدر |
| [Coqui TTS](https://github.com/coqui-ai/TTS) | نماذج تحويل نص إلى كلام | مفتوح المصدر |
| [Bark](https://github.com/suno-ai/bark) | توليد كلام ومؤثرات من النص | مفتوح المصدر |
| [Adobe Podcast](https://podcast.adobe.com/) | تحسين التسجيل وإزالة الضوضاء | ويب |
| [Auphonic](https://auphonic.com/) | تسوية ومعالجة صوت تلقائية | ويب/API |
| [Audacity](https://www.audacityteam.org/) | تسجيل وتحرير صوت | تطبيق سطح مكتب |
| [REAPER](https://www.reaper.fm/) | مونتاج ومكساج صوتي | تطبيق سطح مكتب |

## توليد الموسيقى والمؤثرات الصوتية

| الأداة | الاستخدام | النوع |
|---|---|---|
| [Suno](https://suno.com/) | توليد أغانٍ وموسيقى من وصف | ويب |
| [Udio](https://www.udio.com/) | توليد موسيقى وأغانٍ من وصف | ويب |
| [Stable Audio](https://stableaudio.com/) | موسيقى ومؤثرات صوتية | ويب |
| [AudioCraft / MusicGen](https://github.com/facebookresearch/audiocraft) | توليد موسيقى وصوت مفتوح | مفتوح المصدر |
| [Freesound](https://freesound.org/) | مكتبة مؤثرات صوتية | ويب |
| [Pixabay Music](https://pixabay.com/music/) | موسيقى ومؤثرات مجانية وفق الترخيص | ويب |
| [Mixkit](https://mixkit.co/) | موسيقى ومقاطع ومؤثرات مجانية | ويب |

## الاسكربت والقصة والحوار

| الأداة | الاستخدام | النوع |
|---|---|---|
| [ChatGPT](https://chatgpt.com/) | أفكار واسكربت وتقسيم مشاهد وبرومبتات | ويب/API |
| [Claude](https://claude.ai/) | تطوير قصة وحوار وتحرير سردي | ويب/API |
| [Final Draft](https://finaldraft.com/) | كتابة سيناريو احترافية | تطبيق سطح مكتب |
| [Celtx](https://www.celtx.com/) | سيناريو وتخطيط إنتاج | ويب/تطبيق |
| [WriterDuet](https://writerduet.com/) | كتابة سيناريو تعاونية | ويب/تطبيق |
| [Arc Studio](https://www.arcstudiopro.com/) | كتابة وتخطيط سيناريو | ويب |
| [Scrivener](https://www.literatureandlatte.com/scrivener/) | تنظيم كتابة وبحث وشخصيات | تطبيق سطح مكتب |
| [Notion](https://www.notion.so/) | تنظيم أفكار وجداول محتوى | ويب/تطبيق |

## المونتاج وتحرير الفيديو

| الأداة | الاستخدام | النوع |
|---|---|---|
| [CapCut](https://www.capcut.com/) | مونتاج سريع للسوشيال وترجمة تلقائية | ويب/تطبيق |
| [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) | مونتاج وتلوين ومؤثرات وصوت احترافي | تطبيق سطح مكتب |
| [Adobe Premiere Pro](https://www.adobe.com/products/premiere.html) | مونتاج احترافي | تطبيق سطح مكتب |
| [Final Cut Pro](https://www.apple.com/final-cut-pro/) | مونتاج على macOS | تطبيق سطح مكتب |
| [Shotcut](https://shotcut.org/) | مونتاج مجاني مفتوح المصدر | تطبيق سطح مكتب |
| [Kdenlive](https://kdenlive.org/) | مونتاج مفتوح المصدر | تطبيق سطح مكتب |
| [Descript](https://www.descript.com/) | مونتاج الفيديو بتحرير النص | ويب/تطبيق |
| [VEED](https://www.veed.io/) | مونتاج وترجمة في المتصفح | ويب |
| [OpusClip](https://www.opus.pro/) | قص مقاطع قصيرة من فيديو طويل | ويب |
| [FFmpeg](https://ffmpeg.org/) | تحويل وضغط ومعالجة وسائط بسطر الأوامر | مفتوح المصدر |
| [HandBrake](https://handbrake.fr/) | تحويل وضغط فيديو | تطبيق سطح مكتب |

## الترجمة والتفريغ الصوتي

| الأداة | الاستخدام | النوع |
|---|---|---|
| [Whisper](https://github.com/openai/whisper) | تفريغ كلام إلى نص متعدد اللغات | مفتوح المصدر |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | تفريغ أسرع بنماذج Whisper | مفتوح المصدر |
| [Subtitle Edit](https://www.nikse.dk/subtitleedit/) | إنشاء ومزامنة وترجمة ترجمات | تطبيق سطح مكتب |
| [Aegisub](https://github.com/Aegisub/Aegisub) | تحرير ترجمة متقدم | تطبيق سطح مكتب |
| [DeepL](https://www.deepl.com/) | ترجمة نصوص | ويب/API |

## السيراميك والخزف والتصميم ثلاثي الأبعاد

| الأداة | الاستخدام | النوع |
|---|---|---|
| [Blender](https://www.blender.org/) | نمذجة قطع خزفية وعرضها قبل التنفيذ | مفتوح المصدر |
| [Tinkercad](https://www.tinkercad.com/) | تصميم ثلاثي الأبعاد مبسط وطباعة | ويب |
| [Autodesk Fusion](https://www.autodesk.com/products/fusion-360/overview) | تصميم قوالب وقطع دقيقة | تطبيق سطح مكتب |
| [Nomad Sculpt](https://nomadsculpt.com/) | نحت رقمي على التابلت | تطبيق |
| [Glazy](https://glazy.org/) | وصفات طلاءات خزفية وحاسباتها | ويب |
| [Unreal Engine](https://www.unrealengine.com/) | مشاهد ورسوم واقعية | محرك سطح مكتب |

> ملاحظة: إذا كان المقصود بـ«السيراميك» هو «السينمائي / Cinematic» وليس الخزف، يُستبدل هذا القسم بأدوات اللقطات السينمائية والتلوين مثل DaVinci Resolve وFilmConvert وDehancer.

## تسجيل الشاشة والبث

| الأداة | الاستخدام | النوع |
|---|---|---|
| [OBS Studio](https://obsproject.com/) | تسجيل وبث احترافي | تطبيق سطح مكتب |
| [Loom](https://www.loom.com/) | تسجيل شاشة وكاميرا ومشاركة | ويب/تطبيق |
| [ScreenPal](https://screenpal.com/) | تسجيل وتحرير سريع | ويب/تطبيق |

## موارد مجانية للصور والفيديو

| الأداة | الاستخدام |
|---|---|
| [Unsplash](https://unsplash.com/) | صور مجانية وفق الترخيص |
| [Pexels](https://www.pexels.com/) | صور ومقاطع فيديو مجانية |
| [Pixabay](https://pixabay.com/) | صور ومقاطع وموسيقى مجانية |
| [Openverse](https://openverse.org/) | بحث في مواد مرخصة مفتوحة |

## سير عمل مقترح لصناعة فيديو كامل

1. **الفكرة والاسكربت:** ChatGPT أو Claude لكتابة الاسكربت وتقسيم المشاهد.
2. **الصوت:** ElevenLabs أو Piper للتعليق، وSuno للموسيقى الخلفية.
3. **الصورة والفيديو:** Midjourney أو Leonardo للصور، وKling أو Runway أو Luma لتحريكها.
4. **المونتاج:** CapCut للسرعة أو DaVinci Resolve للاحتراف والتلوين.
5. **الترجمة:** Whisper للتفريغ، وSubtitle Edit أو CapCut للترجمة على الشاشة.
6. **النشر:** Canva للصورة المصغرة، ثم YouTube وTikTok وInstagram.

## المساهمة

لإضافة أداة: افتح Issue أو Pull Request بالتصنيف الصحيح والرابط الرسمي، وتجنب روابط التنزيل غير الرسمية والأدوات التي تنتهك حقوق النشر.
