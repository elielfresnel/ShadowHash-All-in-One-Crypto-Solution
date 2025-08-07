
# **ShadowHash - Solution Crypto Tout-en-Un**
<br>

## **Résumé**
ShadowHash est une plateforme cryptographique complète conçue pour améliorer la sécurité et l'intégrité des données. Développée en **Java pour le backend** et en **HTML/CSS pour le frontend**, elle est **hébergée sur GitHub et AWS Amplify**. La plateforme offre des outils cryptographiques tels que la **sécurité des mots de passe, le chiffrement, le déchiffrement, la génération de hash, la vérification d'intégrité et la détection des menaces**. Elle intègre des **API comme VirusTotal, HaveIBeenPwned et Hackcheck Woventeams** pour la **détection des fuites de données** et le **scan des malwares**.

## **Résumé rapide**
ShadowHash est une plateforme de sécurité cryptographique tout-en-un offrant chiffrement, protection de mot de passe, détection de fuites, intégrité de hash et scan antivirus — propulsée par des algorithmes personnalisés et des intégrations API.

## Installation

Clonez le dépôt et naviguez dans le dossier du projet :

```bash
git clone https://github.com/elielfresnel/ShadowHash-All-in-One-Crypto-Solution.git
cd ShadowHash
```
<br>

## **Fonctionnalités clés**
1. **Vérificateur de fuite d'email** – Vérifie si un email a été compromis via l’API Hackcheck Woventeams.
2. **Vérificateur de fuite de mot de passe** – Utilise l’API HaveIBeenPwned pour vérifier si un mot de passe a été compromis.
3. **Générateur de mot de passe** – Génère des mots de passe forts, y compris des mots de passe sécurisés personnalisés.
4. **Algorithmes de chiffrement** – Supporte AES, 3DES, Blowfish, RSA, et un algorithme spécial personnalisé **ShadowHash**.
5. **Algorithmes de déchiffrement** – Supporte le déchiffrement des méthodes ci-dessus.
6. **Créateur de hash** – Propose des algorithmes de hash (MD5, SHA-1, SHA-256) pour l’intégrité des données.
7. **Vérificateur de comparaison de hash** – Valide l’intégrité des données en comparant les valeurs de hash.
8. **Détecteur de virus** – Utilise l’API VirusTotal pour scanner les fichiers à la recherche de malwares.
<br>

## **Stack Technologique**
- **Frontend :** HTML, CSS
- **Backend :** Initialement Java, puis transition vers **JavaScript (Vanilla JS, Express, Node.js)**
- **Hébergement :** AWS Amplify (intégré à GitHub pour CI/CD)
- **Librairies :** `node-fetch`, `crypto`, `express-fileupload`, `path`
- **APIs utilisées :**
  - Hackcheck Woventeams API (détection fuite email)
  - HaveIBeenPwned API (vérification fuite mot de passe)
  - VirusTotal API (détection malware fichier)
<br>

## **Méthodologie**
1. **Analyse des besoins** – Identification des fonctionnalités de sécurité clés.
2. **Conception** – Architecture système, UI et intégration API.
3. **Développement**
   - **Backend :** Requêtes HTTP sécurisées, hashage de mot de passe, chiffrement/déchiffrement.
   - **Frontend :** UI conviviale, design responsive.
4. **Tests** – Tests unitaires, d’intégration et de sécurité.
5. **Déploiement** – Hébergement sur **AWS Amplify** avec **monitoring via AWS CloudWatch & SNS**.
6. **Maintenance & mises à jour** – Surveillance continue et mises à jour de sécurité.
<br>

## **Résultats**
- Fonctionnalités **cryptographiques clés** implémentées avec succès.
- **Intégration fluide frontend-backend** pour une expérience utilisateur optimale.
- **Protocoles de sécurité solides** comme le hash SHA-1 pour la vérification des fuites de mot de passe.
- **Support de chiffrement multi-couches** adapté aux différents besoins utilisateurs.
- **Scan antivirus en temps réel** via l’API VirusTotal.
<br>

## **Captures d'écran**
Voici quelques captures d’écran de la plateforme ShadowHash :
<br>

### **Page d’accueil**
<br>

![Image](https://github.com/user-attachments/assets/f060ae58-d135-45e7-9e8c-5d4187ba9a05)
<br>
![Image](https://github.com/user-attachments/assets/1ff451fb-fccc-4093-bf0c-cb295615bd2f)
![Image](https://github.com/user-attachments/assets/7acbc062-9424-453a-8935-712d5b24aca4)
<br>
![Image](https://github.com/user-attachments/assets/1ca4f66f-8bb1-4c39-9d83-a2fb19a72d2a)
<br>
![Image](https://github.com/user-attachments/assets/6218ffb7-388b-4ff1-8093-29b3f9a5d88b)
![Image](https://github.com/user-attachments/assets/ede005d7-1961-4bd3-891c-987f49b03081)
<br>
![Image](https://github.com/user-attachments/assets/8f55ae35-9e6b-4023-9dd2-4134c63b92bb)
<br><br>

### **À propos**
<br>

![Image](https://github.com/user-attachments/assets/6b6661bb-521c-4ec2-b8cc-f6b5ce9d1638)
![Image](https://github.com/user-attachments/assets/c7d37581-46cd-46da-bd12-e5aeff570752)
![Image](https://github.com/user-attachments/assets/b999f84c-6d43-4577-bdd5-30fd6714c32a)
<br><br>

### **Conditions d’utilisation**
<br>![Image](https://github.com/user-attachments/assets/69164d76-2c1e-426c-a190-33e7179bd22d)
![Image](https://github.com/user-attachments/assets/bd51e171-872e-43d8-b23f-aa3fee53a066)
![Image](https://github.com/user-attachments/assets/d2103bec-7437-42ae-afc2-021fa5eaa82d)
![Image](https://github.com/user-attachments/assets/1659a5c8-1e4d-4067-b775-26da9d21e89e)


### **Vérificateur de fuite d’email**
![Image](https://github.com/user-attachments/assets/3bf0598f-75b8-4470-bd75-74a7eefdd471)
<br><br>

### **Vérificateur de fuite de mot de passe**
![Image](https://github.com/user-attachments/assets/349756e0-5f16-4d21-bc4b-8004fcfb6a57)
<br><br>

### **Détecteur de force de mot de passe**
![Image](https://github.com/user-attachments/assets/13740d78-f279-421d-a77c-b575dc9e39b2)
<br><br>

### **Générateur de mot de passe**
![Image](https://github.com/user-attachments/assets/339322c8-1bf9-4cab-87f9-0fd17f7a3084)
![Image](https://github.com/user-attachments/assets/f5744e3d-9069-4b36-9264-223f2c3f35fc)
<br><br>

### **Outil de chiffrement**
![Image](https://github.com/user-attachments/assets/e86b4ac7-a769-4a54-a405-d4c643ce1ba9)
![Image](https://github.com/user-attachments/assets/f5d38072-3123-45f9-a114-aa4486541717)
![Image](https://github.com/user-attachments/assets/340ea17a-74bf-46bb-b33e-f18b7b944a4d)
![Image](https://github.com/user-attachments/assets/128ddd80-a082-45cb-8c29-5a01f29b3e00)
![Image](https://github.com/user-attachments/assets/d5a76b9c-4b63-4f03-919f-3103b46aa98a)
<br><br>

### **Outil de déchiffrement**
![Image](https://github.com/user-attachments/assets/29206c6a-1bcd-4726-850e-f4c338b89eda)
![Image](https://github.com/user-attachments/assets/6f2e8c7c-4ae8-48e3-8844-6d48a60ae576)
![Image](https://github.com/user-attachments/assets/a93f9309-aba4-4ea2-b775-7c00e397a49c)
![Image](https://github.com/user-attachments/assets/35b9b848-e531-4952-9877-95498edd4da3)
![Image](https://github.com/user-attachments/assets/9f2fe55d-7cac-46c5-acdd-ca583dfade33)
<br><br>

### **Créateur de hash**
![Image](https://github.com/user-attachments/assets/b5e2137d-b4d7-425a-9dd9-387868621dfe)
![Image](https://github.com/user-attachments/assets/f9d00fda-ab9c-4971-8ddb-a65b015cbbe1)
![Image](https://github.com/user-attachments/assets/de0cdfbe-ab98-4dfc-b086-4acb99d4a47d)
![Image](https://github.com/user-attachments/assets/6ed512c3-0588-48c9-a1b2-c6955b47526b)
<br><br>

### **Vérificateur de comparaison de hash**
![Image](https://github.com/user-attachments/assets/745fa8c7-8745-4f29-afc2-1eba4d5b550b)
![Image](https://github.com/user-attachments/assets/dc90721d-415a-4e57-a912-e75e60d87a9e)
![Image](https://github.com/user-attachments/assets/4e6a56a6-0e15-4f7c-bd3a-63d0fb9c7f6f)
![Image](https://github.com/user-attachments/assets/cb3fcf9c-25b9-4cb4-b92e-f6e8ec4e5861)
<br><br>

### **Détecteur de virus**
![Image](https://github.com/user-attachments/assets/4aa4445c-5b31-412b-a15d-e77ecb3204c8)
<br><br>

## **Conclusion**
ShadowHash est une **plateforme cryptographique puissante et complète** conçue pour la **protection des mots de passe, le chiffrement des données, la vérification d’intégrité et la détection de malwares**. Son déploiement sur **AWS Amplify avec des améliorations de sécurité** garantit **scalabilité, fiabilité et protection en temps réel**. Le projet continue d’évoluer avec un focus sur des **mesures avancées de cybersécurité**.
