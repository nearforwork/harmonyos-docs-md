# 网页接入密码保险箱

网页中的登录表单，登录成功后，用户可将用户名和密码保存到系统密码保险箱中。再次打开该网页时，密码保险箱可以提供用户名、密码的自动填充。

## 手机使用场景

以下以[https://developer.huawei.com/](https://developer.huawei.com/)网站为例：

1. 在网站中输入用户名、密码，登录成功后，ArkWeb会提示将用户名和密码保存到密码保险箱中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Zg5hg3QzR66wBFcULqpzFA/zh-cn_image_0000002815578332.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C7864A6D00A7152EB52F6C26A44590C2EA81E044B9A730D15E69E55FDA8FDE)
2. 再次打开相同的网站，点击用户名或者密码框中时，会弹出密码保险箱的填充提示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/rehul15hTEahhyOFCAi3uQ/zh-cn_image_0000002843858075.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=5272503E84B38D501FFD6421C5E73D6937588264B89E6886300D54AA9AE57BE8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/PyG5bQkfQtS56I9R4--xlw/zh-cn_image_0000002843778095.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=43A7CA1B9ACDFE100EFEAB2528791D01BA3EC690E8150C2484454B327AF8F039)
3. 可以选择提示框中的用户名，通过认证，就能直接在网页中填入之前保存的用户名、密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/b9CmRkyYStGP-cybMyfNyg/zh-cn_image_0000002815738304.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE963258116637E28EE768FAFB0BE97CF4FBCA6B2049821F385DAF7B9EE6549D)
4. 点击"使用其他账号"，选择密码保险箱中保存的其他账号。认证后在网页中填入选择的用户名、密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/KDisOphAR6uGxWFycHtrZw/zh-cn_image_0000002815578334.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=61FB0DE870C6559C3E1B9140B028901C4202576EEB25E7315044D53DFCB536F7)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/EASrtAaIQsuppPuWsDYG5A/zh-cn_image_0000002843858077.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB9B006FEDCCCA7DF4CCE1584AC1BEC8EF533E32E83D58C1A54ECE0012009CA0)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/qewmp2vpRTGq82G8MQNcPQ/zh-cn_image_0000002843778097.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C361CFB26F19C0CD9DCF03C512FE86E4FAC14938D2A15D7DECAB94780BAF0E)
5. 点击"手动输入"或者提示框之外的地方，会弹出小艺输入法，会提示可用于密码填充的用户名和钥匙图标。

   点击用户名可触发在网页中填入用户名、密码；点击钥匙图标，进入选择账号的界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/D4U0bvrNSLqWAvI1KFSoaA/zh-cn_image_0000002815738306.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=A48B12E939DFB2334E15044DB6B49B2B0C31C292D32521B2C8CC2BA1AD06F6B7)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/QbO1x8huTC-g0z_VJySaPQ/zh-cn_image_0000002815578336.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0290FB6A7893D97459C31A20B7ADADA0B202D23E6E769D4D222E62817D02561)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/eZhLMOM7S5OruscRoo-8OQ/zh-cn_image_0000002843858079.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F96B3F6C395572C44DD2B8601212A2C7A0179FA3143759D0D30157B089B1C45B)

## 2in1使用场景

以下以[https://developer.huawei.com/](https://developer.huawei.com/)网站为例：

1. 在网站中输入用户名、密码，登录成功后，ArkWeb会提示将用户名和密码保存到密码保险箱中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/hOcOKY4uSMu3xa5kuFORdA/zh-cn_image_0000002843778099.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=63FA41CCD60654924FB3427C1609E46B653F0FE5023C0E6CB7B3B60BC2F7B515)
2. 再次打开相同的网站，点击用户名或者密码框中时，会弹出密码保险箱的下拉框。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/4-kwwGBRSKy3-q5aH9GUFA/zh-cn_image_0000002815738308.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAD954DC8135CEA902965971F5E9ED5CE87D68BB02DBE6261EB9F7870082CFC6)
3. 选择下拉框中的用户名，通过认证，就能直接在网页中填入之前保存的用户名、密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/cIBhTQspRf6-9D-CMEKicg/zh-cn_image_0000002815578338.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EED2D6B4E6175E5419537C411BF6039CEDA53D5F15250A60A91C919E8526CE1)
4. 也可以点击下拉框中的"使用其他账号"，选择密码保险箱中保存的其他账号。认证后在网页中填入选择的用户名、密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/6z5tV1xPTEWEHggNBAW9NA/zh-cn_image_0000002843858081.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F9A68ECBB00971977C4369933C82130FAF33921DA80B0BEEAFF50627606ADB)

## 网页密码保存规格

1、ArkWeb依赖密码表单提交成功后，触发页面跳转到其他页面，才能触发密码保存。

2、Native应用通过ArkWeb实现H5登录，登录成功后请勿立即销毁ArkWeb实例，否则将无法提示密码保存。

## 网页密码表单规格

ArkWeb使用Chromium智能算法，自动识别网页中的用户名、密码元素。算法对用户名、密码表单的设计，有一定的约束。

### 推荐的密码登录表单

1. 使用静态的登录页面或登录表单元素，而不是通过js脚本在页面中动态插入<form>、<input>等表单元素。

2. 用户名密码输入框均使用<input>元素实现，并集成在同一个<form>内，默认可编辑，登录场景有且最多有一个type="password"类型的<input>元素。

3. 点击按钮触发登录，登录成功后，应当触发跳转到新的页面。

4. 用户名框携带autocomplete="username"，携带id或name属性，并采用如下建议的值，便于算法推断用户名元素：

   ```cpp
   const char* const kUsernameLatin[] = {
       "gatti",      "uzantonomo",   "solonanarana",    "nombredeusuario",
       "olumulo",    "nomenusoris",  "enwdefnyddiwr",   "nomdutilisateur",
       "lolowera",   "notandanafn",  "nomedeusuario",   "vartotojovardas",
       "username",   "ahanjirimara", "gebruikersnaam",  "numedeutilizator",
       "brugernavn", "benotzernumm", "jinalamtumiaji",  "erabiltzaileizena",
       "brukernavn", "benutzername", "sunanmaiamfani",  "foydalanuvchinomi",
       "mosebedisi", "kasutajanimi", "ainmcleachdaidh", "igamalomsebenzisi",
       "nomdusuari", "lomsebenzisi", "jenengpanganggo", "ingoakaiwhakamahi",
       "nomeutente", "namapengguna"};

   const char* const kUserLatin[] = {
       "user",   "wosuta",   "gebruiker",  "utilizator",
       "usor",   "notandi",  "gumagamit",  "vartotojas",
       "fammi",  "olumulo",  "maiamfani",  "cleachdaidh",
       "utent",  "pemakai",  "mpampiasa",  "umsebenzisi",
       "bruger", "usuario",  "panganggo",  "utilisateur",
       "bruker", "benotzer", "uporabnik",  "doutilizador",
       "numake", "benutzer", "covneegsiv", "erabiltzaile",
       "usuari", "kasutaja", "defnyddiwr", "kaiwhakamahi",
       "utente", "korisnik", "mosebedisi", "foydalanuvchi",
       "uzanto", "pengguna", "mushandisi"};

   const char* const kUsernameNonLatin[] = {
    "用户名", "کاتيجونالو", "用戶名", "የተጠቃሚስም",
    "логин", "اسمالمستخدم", "נאמען", "کاصارفکانام",
    "ユーザ名", "όνομα χρήστη", "brûkersnamme", "корисничкоиме",
    "nonitilizatè", "корисничкоиме", "ngaranpamaké", "ຊື່ຜູ້ໃຊ້",
    "användarnamn", "యూజర్పేరు", "korisničkoime", "пайдаланушыаты",
    "שםמשתמש", "ім'якористувача", "کارننوم", "хэрэглэгчийннэр",
    "nomedeusuário", "имяпользователя", "têntruynhập", "பயனர்பெயர்",
    "ainmúsáideora", "ชื่อผู้ใช้", "사용자이름", "імякарыстальніка", "lietotājvārds",
    "потребителскоиме", "uporabniškoime", "колдонуучунунаты", "kullanıcıadı",
    "පරිශීලකනාමය", "istifadəçiadı", "օգտագործողիանունը", "navêbikarhêner", "ಬಳಕೆದಾರಹೆಸರು",
    "emriipërdoruesit", "वापरकर्तानाव", "käyttäjätunnus", "વપરાશકર્તાનામ", "felhasználónév",
    "उपयोगकर्तानाम", "nazwaużytkownika", "ഉപയോക്തൃനാമം", "სახელი", "အသုံးပြုသူအမည်",
    "نامکاربری", "प्रयोगकर्तानाम", "uživatelskéjméno", "ব্যবহারকারীরনাম",
    "užívateľskémeno", "ឈ្មោះអ្នកប្រើប្រាស់"};

   const char* const kUserNonLatin[] = {
    "用户", "użytkownik", "tagatafaʻaaogā", "دکارونکيعکس",
    "用戶", "užívateľ", "корисник", "карыстальнік",
    "brûker", "kullanıcı", "истифода", "អ្នកប្រើ",
    "ọrụ", "ተጠቃሚ", "באַניצער", "хэрэглэгчийн",
    "يوزر", "istifadəçi", "ຜູ້ໃຊ້", "пользователь",
    "صارف", "meahoʻohana", "потребител", "वापरकर्ता",
    "uživatel", "ユーザー", "מִשׁתַמֵשׁ", "ผู้ใช้งาน",
    "사용자", "bikaranîvan", "колдонуучу", "વપરાશકર્તા",
    "përdorues", "ngườidùng", "корисникот", "उपयोगकर्ता",
    "itilizatè", "χρήστης", "користувач", "օգտվողիանձնագիրը",
    "használó", "faoiúsáideoir", "შესახებ", "ব্যবহারকারী",
    "lietotājs", "பயனர்", "ಬಳಕೆದಾರ", "ഉപയോക്താവ്",
    "کاربر", "యూజర్", "පරිශීලක", "प्रयोगकर्ता", "användare",
    "المستعمل", "пайдаланушы", "အသုံးပြုသူကို", "käyttäjä"};

   const char* const kTechnicalWords[] = {
       "uid",         "newtel",     "uaccount",   "regaccount",  "ureg",
       "loginid",     "laddress",   "accountreg", "regid",       "regname",
       "loginname",   "membername", "uname",      "ucreate",     "loginmail",
       "accountname", "umail",      "loginreg",   "accountid",   "loginaccount",
       "ulogin",      "regemail",   "newmobile",  "accountlogin"};

   const char* const kWeakWords[] = {"id", "login", "mail"};
   ```

5. 登录场景，密码框携带autocomplete="current-password"。

6. 用户名框下面紧挨密码框，中间不要插入其他<input>元素（包括不可见的<input>）。

7. 静态页面中的用户名密码框不可见，则需要确保在静态页面中就存在，而不是跳转页面时插入密码表单。

【案例1】：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/6W33p6uxQVK3WjIWadYhoQ/zh-cn_image_0000002843778101.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=78C2EEA5EBA13732F3AD91895BB498DE65E36EB17BBEE887C0960C636A639684)

【案例2】：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/UvgQZptkR2OnoU5LffAAMQ/zh-cn_image_0000002815738310.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A4DB4C526AEA7983C61AF5DC956B6058B8BFE221EBBBF74C96AF7EE07410F07)

### 不支持自动填充的密码登录表单类型

以下场景不会自动弹出账号密码保存提示，如果当前页面存在账号密码保存记录，点击用户名或密码<input>元素仍会触发自动填充弹窗。此时需手动删除已保存的凭据，此后将不再出现自动保存或自动填充弹窗。

1. 初始页面内无用户名密码表单元素，点击登录跳转页面后，新增非<form>类型的用户名密码表单。

2. 用户名输入框type="number"，验证码输入框type="number"，无密码输入框。

3. 页面加载完成，<input>的type属性不是"password"，点击登录才变成"password"类型。

4. 密码<input>元素的autocomplete="one-time-code"或者"cc-*"。

5. 密码<input>元素在没有autocomplete时，id、name属性上能正则匹配到如下one-time-code或者信用卡标识。

   ```cpp
   inline constexpr char16_t kOneTimePwdRe[] =
       u"one.?time|sms.?(code|token|password|pwd|pass)";

   inline constexpr char16_t kCardCvcRe[] =
       u"verification|card.?identification|security.?code|card.?code"
       u"|security.?value"
       u"|security.?number|card.?pin|c-v-v"
       u"|código de segurança"  // pt-BR
       u"|código de seguridad"  // es-MX
       u"|karten.?prüfn"        // de-DE
       u"|(?:cvn|cvv|cvc|csc|cvd|ccv)"
       // We used to match "cid", but it is a substring of "cidade" (Portuguese for
       // "city") and needs to be handled carefully.
       u"|\\bcid\\b|cccid";
   ```

### 不建议使用的密码登录表单类型

针对期望自动弹出账号密码保存提示的场景，不推荐如下方法，可能存在不符合实现预期的问题。推荐写法见[推荐的密码登录表单](#推荐的密码登录表单)。

1. 密码输入框携带了autocomplete="new-password"属性。

2. 用户名和密码元素中间存在其他<input>元素，算法推断出的用户名元素，不符合用户预期。

3. 网页通过JavaScript脚本，变更了<input>元素的焦点或者修改<input>元素的value。

4. 用户名<input>元素上id、name、label内容中匹配到如下密码类型标识：

   ```cpp
   const char* const kNegativeLatin[] = {
       "pin",    "parola",   "wagwoord",   "wachtwoord",
       "fake",   "parole",   "givenname",  "achinsinsi",
       "token",  "parool",   "firstname",  "facalfaire",
       "fname",  "lozinka",  "pasahitza",  "focalfaire",
       "lname",  "passord",  "pasiwedhi",  "iphasiwedi",
       "geslo",  "huahuna",  "passwuert",  "katalaluan",
       "heslo",  "fullname", "phasewete",  "adgangskode",
       "parol",  "optional", "wachtwurd",  "contrasenya",
       "sandi",  "lastname", "cyfrinair",  "contrasinal",
       "senha",  "kupuhipa", "katasandi",  "kalmarsirri",
       "password", "loluszais",  "tenimiafina",
       "second", "passwort", "middlename", "paroladordine",
       "codice", "pasvorto", "familyname", "inomboloyokuvula",
       "modpas", "salasana", "motdepasse", "numeraeleiloaesesi",
       "captcha"};

   const char* const kNegativeNonLatin[] = {
       "fjalëkalim", "የይለፍቃል", "كلمهالسر", "գաղտնաբառ",
       "пароль", "পাসওয়ার্ড", "парола", "密码", "密碼",
       "დაგავიწყდათ", "κωδικόςπρόσβασης", "પાસવર્ડ", "סיסמה",
       "पासवर्ड", "jelszó", "lykilorð", "paswọọdụ",
       "パスワード", "ಪಾಸ್ವರ್ಡ್", "пароль", "ការពាក្យសម្ងាត់",
       "암호", "şîfre", "купуясөз", "ລະຫັດຜ່ານ",
       "slaptažodis", "лозинка", "पासवर्ड", "нууцүг",
       "စကားဝှက်ကို", "पासवर्ड", "رمز", "کلمهعبور",
       "hasło", "пароль", "лозинка", "پاسورڊ",
       "මුරපදය", "contraseña", "lösenord", "гузарвожа",
       "கடவுச்சொல்", "పాస్వర్డ్", "รหัสผ่าน", "пароль",
       "پاسورڈ", "mậtkhẩu", "פּאַראָל", "ọrọigbaniwọle"};
   ```

