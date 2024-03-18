Docker Hub est le registre officiel qui héberge les images Docker. Il permet aux utilisateurs de télécharger des images publiques pour utiliser dans leurs conteneurs Docker. Voici comment vous pouvez télécharger des images depuis Docker Hub.

### Prérequis
* Avoir Docker installé sur votre machine.
* Avoir une connexion internet active.

### Étapes pour télécharger des images

* Ouvrir le Terminal ou l'Invite de Commandes : Lancez votre terminal sous Linux ou macOS, ou l'invite de commandes sous Windows.

* Rechercher l'Image souhaitée : Avant de télécharger une image, vous pouvez vouloir rechercher les images disponibles sur Docker Hub. Utilisez la commande suivante pour rechercher une image :
`docker search nom_de_l_image`
Remplacez nom_de_l_image par le nom de l'image que vous souhaitez rechercher. Cela vous retournera une liste d'images disponibles liées à votre recherche.

* Télécharger l'Image : Une fois que vous avez identifié l'image que vous souhaitez utiliser, vous pouvez la télécharger en utilisant la commande docker pull. Par exemple, pour télécharger l'image officielle de Ubuntu, vous utiliserez :

`docker pull ubuntu`

Par défaut, cette commande télécharge l'image avec le tag latest, qui correspond à la dernière version disponible. Si vous souhaitez télécharger une version spécifique de l'image, vous devez spécifier le tag après le nom de l'image :

`docker pull ubuntu:18.04`

Dans cet exemple, vous téléchargerez l'image Ubuntu version 18.04.

### Après le Téléchargement

Une fois l'image téléchargée, elle est stockée localement sur votre machine. Vous pouvez vérifier les images disponibles en utilisant la commande :
`docker images`

Vous êtes maintenant prêt à utiliser l'image téléchargée pour créer et lancer un conteneur Docker.

### Conseils Utiles

**Nettoyage :** Au fil du temps, votre système peut accumuler de nombreuses images Docker, y compris des versions obsolètes. Pour libérer de l'espace, pensez à supprimer les images non utilisées en utilisant la commande :

`docker image prune`

**Documentation Officielle** : Pour plus d'informations sur les images Docker et Docker Hub, consultez [la documentation officielle](https://docs.docker.com/get-started/overview/).

En suivant ces étapes, vous serez capable de télécharger efficacement des images depuis Docker Hub pour les utiliser dans vos projets Docker.

Retour à la [page principale.](https://github.com/olexdziuba/docker/wiki)

