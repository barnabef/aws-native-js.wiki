# Avertissement
En déployant ce projet dans AWS, vous allez fort probablement devoir défrayer des coûts.  Tout en essayant de limiter les coûts au minimum, il se pourrait que certaines fonctionnalités utilisent des services plus coûteux.  Je tenterai de noter quand un service fera augmenter la facture sensiblement, mais le but n'est pas d'avoir une évaluation précise des coûts qui seront facturés.

# Prérequis
Pour déployer ce projet, vous devez tout d'abord installer quelques outils:
1. Avoir un compte AWS et avoir configuré les clés d'accès sur votre poste.  Par défaut, les scripts CDK utilisent ce moyen pour communiquer avec AWS.  Voir: https://docs.aws.amazon.com/fr_fr/cli/latest/userguide/cli-configure-files.html
1. Installer le CDK localement.  Voir https://docs.aws.amazon.com/cdk/latest/guide/getting_started.html (Désolé, il ne semble pas y avoir de version française de cette page)
1. Faire une fourche (fork) de ce dépôt de source dans votre compte github
1. [Créer un clé d'accès dans votre compte github pour permettre l'accès à CodePipeline.](github_setup)
1. [Créer une clé secrète dans votre compte AWS pour stocker la clé d'accès GitHub](aws_setup)