# tp6-security
<img width="733" height="405" alt="0" src="https://github.com/user-attachments/assets/13bbc24b-984b-457c-8ab6-95cf93b5eb9e" />
<img width="1018" height="722" alt="1" src="https://github.com/user-attachments/assets/563b4f92-0a33-4a4c-8a7b-d21e3bed989e" />
<img width="1435" height="618" alt="2" src="https://github.com/user-attachments/assets/e6e979f4-443d-4e47-b8c0-8b4520babd54" />
<img width="1421" height="333" alt="3" src="https://github.com/user-attachments/assets/cc3a3ca7-4833-453d-aff2-56d4096a9c55" />
<img width="1203" height="532" alt="4" src="https://github.com/user-attachments/assets/ce12c2da-c563-424f-8f5a-1ac14321eee8" />
<img width="1415" height="415" alt="5" src="https://github.com/user-attachments/assets/d585ae30-f9d9-4adf-bd8c-62f540685df7" />
<img width="1415" height="670" alt="6" src="https://github.com/user-attachments/assets/0f1fff53-90ac-4991-b829-ee1a11132c9b" />
<img width="1411" height="528" alt="7" src="https://github.com/user-attachments/assets/a19564a0-cf90-41e0-a423-db5db198ffab" />
<img width="765" height="758" alt="8" src="https://github.com/user-attachments/assets/a5e477f4-9ce8-469f-b3b4-12af6e2d491d" />


🧩 Application : Uncrackable Level 2
Package : owasp.mstg.uncrackable2
Type : Challenge de reverse engineering / sécurité Android (OWASP MSTG)

🔍 Points clés détectés
1. Protections anti-reversing actives
Anti-debug : Debug.isDebuggerConnected()

Anti-VM / émulateur : vérification de Build.TAGS

2. Native library (libfoo.so)
Présente pour x86 et armeabi-v7a

NX bit activé ✅

Stack canary activé ✅

Full RELRO ✅

Symboles non strippés → facilite l’analyse

Pas de Fortify → vulnérabilité possible (strcpy, gets, etc.)

3. Signature APK
Signature v1 + v2 (pas v3/v4)

Vulnérabilité Janus présente (v1 seul sur Android 5.0–8.0)

Certificat auto-signé (valable jusqu’en 2043)

4. Composants exportés
Aucune activité/service/receiver exporté → bonne isolation

5. Capacités sensibles identifiées
Chargement de bibliothèque native

Opérations fichier locales

⚠️ Risques / faiblesses
Type	Niveau
Janus signature	⚠️ Warning
Pas de Fortify	⚠️ Warning
Anti-debug contournable	🟡 Classique
Symboles présents	🔍 Facilite le reverse
✅ Conclusion générale
Uncrackable Level 2 est une application volontairement sécurisée (challenge) avec :

Une native library bien protégée (NX, canary, RELRO)

Des checks anti-reversing actifs

Une signature mixte v1/v2 (faiblesse Janus acceptable dans ce contexte)

Aucune surface d’attaque via composants exportés

🔐 Objectif probable :
Cacher un secret (flag) dans le code natif ou via un mécanisme anti-tampering.

📌 Si vous devez cracker cette APK :

Contourner isDebuggerConnected()

Analyser libfoo.so (IDA/Ghidra)

Surveiller les appels JNI pour extraire la logique secrète
