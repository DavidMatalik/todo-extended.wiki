install followed by https://firebase.google.com/docs/web/setup?authuser=0

1.  firebase.google.com 
1.1 Projekt erstellen => todo-extended
2.  Firebase zu meiner Web-App hinzufügen
2.1 App registrieren => App-Nickname=todo-extended-app => mit Firebase Hosting (todo-extended)
2.  Firebase SDK hinzufügen
Kopieren Sie diese Skripts und fügen Sie sie am unteren Ende des Tags <body> ein. Beachten Sie jedoch folgendes, bevor Sie Firebase-Dienste verwenden:


<!-- The core Firebase JS SDK is always required and must be listed first -->
<script src="/__/firebase/8.2.1/firebase-app.js"></script>

<!-- TODO: Add SDKs for Firebase products that you want to use
     https://firebase.google.com/docs/web/setup#available-libraries -->

<!-- Initialize Firebase -->
<script src="/__/firebase/init.js"></script>

In unseren Ressourcen erhalten Sie weitere Informationen zu Firebase für das Web: Startleitfaden, Web SDK API-Referenz, Beispiele
2.1 Additional init steps are required => 
2.1.1 npm install --save firebase
...

3. Firebase CLI installieren
Sie benötigen das Befehlszeilentool Firebase CLI, um Ihre Website mit Firebase Hosting zu hosten.

Führen Sie den folgenden npm-Befehl aus, um die Kommandozeile zu installieren oder auf die neueste Version zu aktualisieren.
npm install -g firebase-tools

Gibt es Schwierigkeiten? Lesen Sie in der Referenz zur Firebase CLI nach oder ändern Sie die npm-Berechtigungen

4. In Firebase Hosting bereitstellen
Sie können sie jetzt oder später  bereitstellen. Öffnen Sie zum Bereitstellen ein Terminalfenster und rufen Sie dann Ihre Web-App auf oder erstellen Sie ein Stammverzeichnis dafür.

In Google anmelden
firebase login
* Hier muss man sich mit einem Google Account authentifizieren

Ihr Projekt initiieren
Führen Sie diesen Befehl aus dem Stammverzeichnis der App aus:
firebase init


PS C:\Users\NB-CNSK\source\repos\todo-extended> firebase init

     ######## #### ########  ######## ########     ###     ######  ########
     ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
     ######    ##  ########  ######   ########  #########  ######  ######
     ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
     ##       #### ##     ## ######## ########  ##     ##  ######  ########

You're about to initialize a Firebase project in this directory:

  C:\Users\NB-CNSK\source\repos\todo-extended

? Are you ready to proceed? Yes
? Which Firebase CLI features do you want to set up for this folder? Press Space to select features, then Enter to confirm your choices. Hosting: Configure and deploy Firebase Hosting sites

=== Project Setup

First, let's associate this project directory with a Firebase project.
You can create multiple project aliases by running firebase use --add,
but for now we'll just set up a default project.

? Please select an option: Use an existing project
? Select a default Firebase project for this directory: todo-extended (todo-extended)
i  Using project todo-extended (todo-extended)

=== Hosting Setup

Your public directory is the folder (relative to your project directory) that
will contain Hosting assets to be uploaded with firebase deploy. If you
have a build process for your assets, use your build's output directory.

? What do you want to use as your public directory? dist
? Configure as a single-page app (rewrite all urls to /index.html)? Yes
? Set up automatic builds and deploys with GitHub? Yes
? File dist/index.html already exists. Overwrite? No
i  Skipping write of dist/index.html

i  Detected a .git folder at C:\Users\NB-CNSK\source\repos\todo-extended
i  Authorizing with GitHub to upload your service account to a GitHub repository's secrets store.

Visit this URL on this device to log in:
https://github.com/login/oauth/authorize?client_id=89cf50f02ac6aaed3484&state=453192883&redirect_uri=http%3A%2F%2Flocalhost%3A9005&scope=read%3Auser%20repo%20public_repo

Waiting for authentication...

+  Success! Logged into GitHub as krazhopper

? For which GitHub repository would you like to set up a GitHub workflow? (format: user/repository) david-88/todo-extended

+  Created service account github-action-320177385 with Firebase Hosting admin permissions.
+  Uploaded service account JSON to GitHub as secret FIREBASE_SERVICE_ACCOUNT_TODO_EXTENDED.
i  You can manage your secrets at https://github.com/david-88/todo-extended/settings/secrets.

? Set up the workflow to run a build script before every deploy? (y/N)
+  Created workflow file C:\Users\NB-CNSK\source\repos\todo-extended\.github/workflows/firebase-hosting-pull-request.yml
? Set up automatic deployment to your site's live channel when a PR is merged? (Y/n) n
? Set up automatic deployment to your site's live channel when a PR is merged? Yes
? What is the name of the GitHub branch associated with your site's live channel? help

+  Created workflow file C:\Users\NB-CNSK\source\repos\todo-extended\.github/workflows/firebase-hosting-merge.yml

i  Action required: Visit this URL to revoke authorization for the Firebase CLI GitHub OAuth App:
https://github.com/settings/connections/applications/89cf50f02ac6aaed3484
i  Action required: Push any new workflow file(s) to your repo

i  Writing configuration info to firebase.json...
i  Writing project information to .firebaserc...

+  Firebase initialization complete!

Web-App bereitstellen, wenn Sie soweit sind
Legen Sie die statischen Dateien (z. B. HTML, CSS, JS) im Bereitstellungsverzeichnis Ihrer App ab (Standard ist "öffentlich"). Führen Sie anschließend diesen Befehl aus dem Stammverzeichnis der App aus:
firebase deploy

Nach der Bereitstellung können Sie Ihre App über todo-extended.web.app ansehen

Brauchen Sie Hilfe? In der Dokumentation zu Hosting finden Sie nützliche Informationen.

# David firebase install protocol
1. git fetch
2. git checkout firbase
3. Login firebase console via browser
4. open VS Code 
5. npm install => firebase wird installiert
6. npm install -g firebase-tools => CLI firebase wird installiert
7. firebase login => Firbase CLI wird authentifiziert
8. firebase deploy => success
