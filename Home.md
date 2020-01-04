Welcome to the sysbus wiki!

### Konami Code

Il y a une trace du [Konami Code](https://en.wikipedia.org/wiki/Konami_Code) dans la Livebox 4 !

Dans le JavaScript chapeau [http://livebox.home/mhsLoader-built.js](http://livebox.home/mhsLoader-built.js), chercher 38384040373937396665.

### Mise à jour firmware SG40_sip-fr-2.19.2.1_7.21.3.1

En janvier 2017 Orange a déployé une mise à jour du firmware pour les Livebox 4.

Cette mise à jour rend caduque l'authentification par la requête [http://livebox.home/authenticate]. Il faut passer par une requête /ws formatée de manière précise et le header `Authorization: X-Sah-Login`.


### Livebox firmware 3.x

le point d'entrée javascript a changé:
```bash
curl -s http://livebox.home/mhsLoader.js | js-beautify
curl -s http://livebox.home/loader.js | js-beautify
curl -s http://livebox.home/common/commonLoader.js | js-beautify
```

