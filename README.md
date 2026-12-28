# LAB 46 — مختبر هندسة تقنية النانو والأنظمة الكهروميكانيكية الدقيقة | Nanotechnology & MEMS Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- **المعاينة | Preview:** https://murtaza-omr.github.io/lab-nanotech-mems/
- **المستودع | Repository:** https://github.com/Murtaza-omr/lab-nanotech-mems
- **المنصة الموحدة | Unified platform:** https://murtaza-omr.github.io/murtaza-engineering-labs/
- **منصة المطور مرتضى | Mortada Platform:** https://murtaza-omr.github.io/

> ⚠ نماذج تعليمية مبسّطة/تقريبية موسومة بحدود موثقة — ليست قياسات حقيقية ولا تصميم تصنيع ولا بديل FEM/TCAD أو مهندس مختص. معاملات المواد المسبقة تقريبية.
> ⚠ Educational simplified/approximate models, labelled with documented limits — not real measurements, not fabrication design, and not a substitute for FEM/TCAD or a specialist engineer. Preset material parameters are approximate.

## ما هذا المختبر؟ | What is this lab?

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بلوحة تحكم حية من 18 مؤشراً محسوباً فعلياً من مدخلاتك، ومنحنى Brus، وسجل أحداث حقيقي، وصابونة AI تجيب محلياً عن المشروع والبيانات الحية والأسئلة العامة عبر خدمة صابونة:

1. **نقطة كمومية (Brus)** — طاقة فجوة مقابل نصف القطر، طول موجة الانبعاث، نصف قطر بور الإكسيتوني؛ مواد CdSe/ZnO/Si بمعاملات تقريبية موسومة قابلة للتعديل، وتنبيه حدود Brus عند الأحجام الصغيرة جداً.
2. **عارضة MEMS كابولية** — جساءة k، تردد رنين f₀ بكتلة فعّالة 0.2427، انحراف ساكن، إجهاد جذر أقصى، جهد انهيار pull-in وقوة كهروستاتيكية بنموذج صفيحة متوازية موسوم يهمل الحواف.
3. **مقياس تسارع MEMS مبسّط موسوم** — حساسية إزاحة وسعوية تفاضلية تقريبية، وضوضاء براونية حرارية-ميكانيكية فقط.
4. **جسيمات نانوية** — نسبة سطح/حجم، مساحة سطح نوعية، انتشار Stokes–Einstein، ترسيب Stokes ورقم بيكليه، مع تنبيه حدود الاستمرارية/الانزلاق.
5. **أغشية رقيقة وانتشار** — انتشارية أرينيوس D(T)، طول انتشار √(Dt)، مقاومة صفيحة Rs=ρ/t، وسماكة ترسيب من معدل×زمن.
6. **نفق كمومي/STM** — معامل اضمحلال κ، نفاذية تقريبية exp(−2κd)، تغيّر التيار النسبي مع المسافة (حاجز مستطيل موسوم).
7. **تلامس هيرتز/AFM مبسّط موسوم** — نصف قطر تلامس وضغط أقصى وجساءة تلامس؛ ليس بديل Oliver–Pharr الكامل صراحةً.
8. **CSV أحجام جسيمات صارم** — عمود `diameter_nm` فقط؛ رفض كامل بلا تطبيع صامت للفاسد/غير الرقمي/≤0/غير المنتهي (بما فيه `1e-999`)؛ mean/median/std وD10/D50/D90 وCV ومدرّج تكراري، وعيّنة اصطناعية موسومة.
9. **تصدير CSV/JSON** فعلي للنتائج الحالية (CSV معقّم ضد حقن الصيغ).

An interactive bilingual university lab (Arabic RTL / English LTR) with a live dashboard of 18 indicators actually computed from your inputs, a Brus curve, a real event log, and Sabouna AI answering locally about the project and live data, with general questions via the Sabouna service: (1) Brus quantum dot with labelled approximate CdSe/ZnO/Si parameters and small-size limits; (2) MEMS cantilever stiffness, first-mode resonance, static deflection, root stress, and labelled parallel-plate pull-in neglecting fringing; (3) labelled simplified accelerometer sensitivity and Brownian noise only; (4) nanoparticle surface/volume, specific surface area, Stokes–Einstein diffusion, Stokes settling and Péclet number with continuum/slip limits; (5) Arrhenius diffusivity, √(Dt), sheet resistance and deposition thickness; (6) rectangular-barrier tunneling κ and exp(−2κd); (7) simplified Hertz/AFM contact, explicitly not full Oliver–Pharr; (8) strict one-column `diameter_nm` CSV with full rejection and no silent normalization (including `1e-999` underflow), statistics, histogram and a labelled synthetic sample; (9) real CSV/JSON export of current results.

## طريقة الاستخدام خطوة بخطوة | Step-by-step usage

### بالعربي
1. افتح رابط المعاينة — لوحة التحكم الحية (18 مؤشراً) ومنحنى Brus في الأعلى ويتحدثان مع كل تغيير.
2. القسم ١: اختر مادة (معاملات تقريبية موسومة) أو عدّل Eg والكتل الفعّالة وε، وحرّك نصف القطر R — راقب E وλ وaB وتنبيه الحصر القوي.
3. القسم ٢: عدّل أبعاد العارضة والقوة والفجوة والجهد — راقب k وf₀ والانحراف وإجهاد الجذر وV_pull-in، وانتبه لتحذير تجاوز g/3.
4. القسم ٣: عدّل الكتلة والجساءة وQ — راقب حساسية µm/g وfF/g وأرضية الضوضاء البراونية.
5. القسم ٤: عدّل قطر الجسيم والكثافات واللزوجة — قارن الانتشار بالترسيب عبر بيكليه.
6. القسم ٥: عدّل D₀ وEa والحرارة لطول الانتشار، وρ والسماكة لمقاومة الصفيحة، ومعدل/زمن الترسيب للسماكة.
7. القسم ٦: عدّل الحاجز φ والمسافة d لترى κ والنفاذية الأسية.
8. القسم ٧: عدّل نصف قطر الطرف وE* والحمل لنصف قطر التلامس والضغط الأقصى.
9. القسم ٨: الصق CSV بعنوان `diameter_nm` ثم «حلّل CSV»، أو ارفع ملفاً فيُحلَّل فوراً، أو جرّب العيّنة الاصطناعية الموسومة؛ أي صف فاسد يرفض الكل برسالة تحدد الصف.
10. صدّر CSV/JSON من القسم ٩، واسأل صابونة AI (الكرة الحمراء) عن البيانات الحية أو سؤالاً عاماً، وبدّل اللغة بزر English/العربية أعلى الصفحة.

### In English
1. Open the preview link — the live dashboard (18 indicators) and Brus curve sit at the top and update with every change.
2. §1: pick a material (labelled approximate parameters) or edit Eg, effective masses and ε, and move radius R — watch E, λ, aB and the strong-confinement warning.
3. §2: adjust beam dimensions, force, gap and voltage — watch k, f₀, deflection, root stress and V_pull-in, and heed the g/3 warning.
4. §3: adjust mass, stiffness and Q — watch µm/g and fF/g sensitivity and the Brownian noise floor.
5. §4: adjust particle diameter, densities and viscosity — compare diffusion vs settling via the Péclet number.
6. §5: adjust D₀, Ea and temperature for diffusion length, ρ and thickness for sheet resistance, and rate/time for deposited thickness.
7. §6: adjust barrier φ and distance d to see κ and exponential transmission.
8. §7: adjust tip radius, E* and load for contact radius and peak pressure.
9. §8: paste a CSV headed `diameter_nm` and press Analyze CSV, upload a file (analyzed immediately), or try the labelled synthetic sample; any bad row rejects everything with a row-naming message.
10. Export CSV/JSON from §9, ask Sabouna AI (the red sphere) about live data or a general question, and toggle language with the English/العربية button at the top.

## حدود النموذج | Model limits

كل قسم داخل المختبر يوثّق معادلاته وحدوده. باختصار: Brus كتلة فعّالة/كرة/كولوم بسيط يبالغ عند R الصغير؛ الانهيار صفيحة متوازية تهمل الحواف وتوزع الانحراف؛ الضوضاء براونية فقط بلا إلكترونيات قراءة؛ Stokes/Stokes–Einstein وسط مستمر بلا انزلاق؛ √(Dt) مرتبة مقدار لا حل Fick كامل وRs بغشاء منتظم؛ النفق حاجز مستطيل نسبي لا تيار STM مطلق؛ هيرتز مرن بلا التصاق وليس Oliver–Pharr. التفاصيل في [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md) والمراجع في [docs/REFERENCES.md](docs/REFERENCES.md).

Each section documents its equations and limits in the lab. In short: Brus is effective-mass/sphere/simple-Coulomb and overestimates at small R; pull-in is parallel-plate neglecting fringing and deflection distribution; noise is Brownian only without readout electronics; Stokes/Stokes–Einstein assume continuum/no-slip; √(Dt) is order-of-magnitude, not a full Fick solution, and Rs assumes a uniform film; tunneling is a relative rectangular-barrier estimate, not absolute STM current; Hertz is elastic, adhesion-free, and not Oliver–Pharr. Details in [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md), references in [docs/REFERENCES.md](docs/REFERENCES.md).

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
- Preview: https://murtaza-omr.github.io/lab-nanotech-mems/ · Repository: https://github.com/Murtaza-omr/lab-nanotech-mems
- Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/ · Mortada Platform: https://murtaza-omr.github.io/

رخصة MIT — انظر [LICENSE](LICENSE). | MIT License — see [LICENSE](LICENSE).
