## Liste de commandes utiles

### Installation projet
1. Ajouter dans `android/app/src/debug/AnroidManifest.xml` :
> ```xml
> <manifest>
> 	<application>
> 		<meta-data
> 			android:name="com.google.android.geo.API_KEY"
> 			android:value="YOUR_GOOGLE_API_KEY"
> 			/>
> 	</application>
> </manifest>
> ```

2. Modifier `config.json`
> Si vous avez un environement local vous devrez ajuster votre `config.json` attention à ne pas commit les changements si c'est une configuration local et non la configuration déployer grand public

3. Installation dépendance
> ```bash
> npm i
> ```


### Lancement projet
1. Préparrer l'environnement
> Ayez soit un émulateur prêt soit un télphone connecté en USB, pour ce dernier cas penser à activer le débogage USB sur l'appareil puis sur la machine faite `adb devices` et vérifier la présence de l'appareil

2. Lancement metro
> ```bash
> npx react-native start
> ```
> ⚠️ Cette commande ne vous rendra pas votre prompt et devra rester lancer tant que vous débugger votre application
> Vous pouvez utiliser des astuces comme `nohup` `screen` pour récupérer votre prompt mais cela est déconseiller étant donné la possibilité d'intéraction que fourni metro


3. Lancement application
> ```bash
> npm run android
> ```

### Génération release
Avant de suivre les étapes disponible sur https://reactnative.dev/docs/0.66/signed-apk-android
Assuez-vous d'avoir fait suivre la clé gmap dans `android/app/src/main/AnroidManifest.xml`
comme déjà expliquer dans la première partie de l'installation du projet

## Note utile

### Refresh automatique

À l'enregistrement de fichier si metro est lancer et l'application lancer sur l'appareil ou sur l'émulateur alors l'application se rafraichit automatiquement cependant le rafraichissement n'étant pas complet s'il s'agit ni d'assets ou de vue principal alors il conseillé de rafraichir complètement l'application afin d'évité tout bug du au refresh pour cela depuis le shell avec metro appuyez sur `r`

