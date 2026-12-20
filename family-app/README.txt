Deepak ka Gift — Direct Update kaise kaam karta hai
====================================================
App khulte hi ye file check karta hai:
https://deepak-designer-portfolio.onrender.com/family-app/version.json
Agar version.json ka versionCode phone wale app se bada hai, to
"Naya update aaya hai" dikhta hai. Update Karo dabane par apkUrl
se APK download hokar install screen khulti hai. "Baad me" dabaye
to us din phir nahi dikhta, agle din dikhta hai.

Aage naya update publish karna ho to:
1. AndroidManifest.xml me versionCode badhao (23 ke baad 24, 25...)
2. APK banao: index.html ko android/assets/ me copy karke build.sh chalao
   (wahi debug.keystore, warna update install nahi hoga)
3. Repo gdeepakkumar065-tech/deepak-designer-portfolio me
   family-app/Deepak-ka-Gift.apk nayi file se badlo aur
   family-app/version.json me naya versionCode + notes likho
   (binary APK GitHub API base64 PUT se jata hai:
    python3 ~/workspace/custom-connectors/custom.github/bin/github.py
    upload gdeepakkumar065-tech deepak-designer-portfolio <staging-dir>
    — file pehle se ho to API ko purani file ka sha chahiye hota hai)
4. Render deploy ke baad live URL khol kar check karo.
Family ko kuch bhejna nahi padega, app khulte hi update dikhega.
