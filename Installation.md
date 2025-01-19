## Installation

Cette section explique comment installer et configurer CGSIM. Vous pouvez choisir l'une des deux méthodes d'installation en fonction de votre niveau d'expertise ou de vos préférences.

### Mode Tout Fait

Si vous préférez une installation rapide et simple, cette méthode est faite pour vous. Suivez ces étapes pour démarrer facilement CGSIM.

#### Étapes détaillées

1. **Cloner le dépôt :**  
   Si ce n'est pas déjà fait, commencez par cloner le dépôt du projet.
   ```bash
   git clone https://github.com/xb86/Protocole-CGSIM.git
   ```

2. **Naviguer dans le répertoire du projet :**  
   Allez dans le répertoire du projet cloné.
   ```bash
   cd Protocole-CGSIM
   ```

3. **Configurer l'environnement avec le fichier `.env` :**  
   Ce fichier contient les variables nécessaires à la configuration de l'application. Si ce fichier n'est pas encore présent, vous pouvez en créer un en vous basant sur le fichier d'exemple `.env.example`.

   Exemple d'utilisation du fichier `.env` :
   ```bash
   cp .env.example .env
   ```
   Ouvrez ensuite le fichier `.env` et ajustez les paramètres essentiels tels que les informations de base de données ou les clés API.

4. **Modifier `payment_execution.py` pour intégrer le paiement réel :**  
   Le fichier `payment_execution.py` gère l'exécution des paiements. Vous devez y insérer le code qui interagira avec le processeur de paiement réel que vous souhaitez utiliser.

   **Exemple d'intégration avec un processeur de paiement (ex. Stripe) :**  
   Vous pouvez utiliser un processeur de paiement comme Stripe, PayPal ou un autre service de votre choix. Voici un exemple d'intégration avec Stripe :

   ```python
   import stripe

   # Remplacez par vos propres clés API Stripe
   stripe.api_key = "sk_test_your_api_key_here"

   def execute_payment(amount, currency="usd"):
       try:
           # Créez un paiement
           payment_intent = stripe.PaymentIntent.create(
               amount=amount,  # Montant en cents (par exemple, 1000 pour 10 USD)
               currency=currency
           )
           return payment_intent
       except stripe.error.StripeError as e:
           # Gérez les erreurs spécifiques à Stripe
           print(f"Erreur Stripe : {e.user_message}")
           return None
   ```

   **Créer votre propre intégration :**  
   Si vous préférez utiliser un autre processeur de paiement, vous devez ajuster le code en fonction de l'API que vous utilisez. Assurez-vous de lire la documentation de votre fournisseur pour comprendre comment intégrer leur système de manière sécurisée.

   **Important :** Si vous ne savez pas comment implémenter un processeur de paiement, il est recommandé de consulter un développeur expérimenté ou de suivre les guides fournis par le service de paiement choisi.

5. **Utiliser Make pour configurer et démarrer les services :**

   La commande `make setup` configure automatiquement votre environnement.
   ```bash
   make setup
   ```

6. **Démarrer les services avec `make start` :**  
   Une fois la configuration terminée, vous pouvez démarrer CGSIM avec la commande suivante :
   ```bash
   make start
   ```

   Cette méthode utilise les configurations par défaut et devrait démarrer rapidement l'application.

### Mode Avancé

Pour les utilisateurs expérimentés qui souhaitent un contrôle total sur l'installation et la configuration, voici comment procéder.

#### Installation Manuelle

1. **Créer un environnement virtuel Python :**  
   Pour éviter d'installer les dépendances globalement, il est conseillé de créer un environnement virtuel Python.
   ```bash
   python3 -m venv venv
   ```

2. **Activer l'environnement virtuel :**
   - Sur Linux/macOS :
     ```bash
     source venv/bin/activate
     ```
   - Sur Windows :
     ```bash
     venv\Scripts\activate
     ```

3. **Installer les dépendances avec pip :**  
   Une fois l'environnement virtuel activé, installez les dépendances nécessaires via `pip`.
   ```bash
   pip install -r requirements.txt
   ```

#### Docker-Compose

Si vous préférez utiliser Docker pour gérer l'environnement et les services de CGSIM, voici comment configurer Docker-Compose.

1. **Exemple de fichier `docker-compose.yml` :**

   Voici un exemple de fichier `docker-compose.yml` pour démarrer les services CGSIM avec Docker :

   ```yaml
   version: '3'

   services:
     app:
       image: python:3.8
       container_name: cgsim_app
       command: python3 app.py
       volumes:
         - .:/app
       ports:
         - "5000:5000"
       environment:
         - DATABASE_URL=postgres://user:password@db:5432/cgsim
     db:
       image: postgres:latest
       container_name: cgsim_db
       environment:
         POSTGRES_USER: user
         POSTGRES_PASSWORD: password
         POSTGRES_DB: cgsim
       volumes:
         - cgsim_db_data:/var/lib/postgresql/data
       ports:
         - "5432:5432"
   volumes:
     cgsim_db_data:
   ```

2. **Démarrer les services avec Docker-Compose :**  
   Pour démarrer les services en utilisant Docker-Compose, exécutez cette commande dans le répertoire contenant le fichier `docker-compose.yml` :
   ```bash
   docker-compose up -d
   ```

3. **Arrêter les services :**  
   Pour arrêter les services, utilisez la commande suivante :
   ```bash
   docker-compose down
   ```

---

### Avertissement sur la Licence et la Responsabilité

CGSIM est publié sous la **Licence BSD 3-Clause**. Vous pouvez utiliser, modifier et distribuer le code, mais vous devez respecter les conditions de la licence.

**Responsabilité :**  
L'intégration d'un processeur de paiement réel comporte des risques de sécurité et de conformité. Il est de votre responsabilité de vous assurer que votre intégration respecte les réglementations locales, les exigences de sécurité et les meilleures pratiques. **Nous ne sommes pas responsables des conséquences négatives découlant d'une mauvaise utilisation ou d'une mauvaise configuration des paiements.**
