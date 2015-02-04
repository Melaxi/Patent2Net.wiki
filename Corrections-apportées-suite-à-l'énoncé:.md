Enoncé:
1) connexion et identification à GitHub. Installez le client de votre
choix et clonez P2N sur vos machines. GitHub est un outil de gestion de
révisions de développement. L'outil vous permettra de suggérer des
révisions de publications (que je contrôlerai, vous ne pouvez pas faire
de bêtises donc zéro stress, je dois en sus accréditer votre compte).
Cette étape vous donnera également le droit de contribuer au Wiki.
>-------------------------------------------------<
2) Si vous avez la moindre question --> sur le Wiki. En français (en
respect de la loi Toubon et pour contribuer à la francophonie). D'autres
se chargeront bien un jour de la version anglaise ^_^. N'hésitez pas à
user de votre bon sens de spécialiste de l'information pour classer
correctement vos questions (rubriques ou pages...comme vous voulez mais
classés selon : installation, FAQ, boggues et erreurs à minima).
>-------------------------------------------------<
3) Enfin, vous pouvez commencer. En lançant compile.bat vous obtiendrez
une distribution fonctionnelle de patent2net et utilisable sans python
dans le répertoire dist.
Avant de soumettre une modification relancez là. Exemptez le répertoire
dist de tout upload sur git.
>-------------------------------------------------<
4) Dans le répertoire développement vous trouverez des fichiers
P2N-nomDeReseau.py.
Ils sont une déclinaison vite faite de P2N-v5.py qui génère le réseau de
toutes les entités bibliographiques au complet.
Ainsi, P2N-authors génère le réseau des inventeurs. P2N-applicants celui
des applicants etc.
Chaque fichier est (un peu documenté). à l'aide d'une requête simple
(foie gras donne 65 brevets, c'est raisonnable), vous pourrez facilement
comprendre le fonctionnement de ces fichiers en suivant dans le débogueur.
4.0) Nettoyez le code en ventilant ce qui est nécessaire dans une des
bibliothèques d'outils, n'hésitez pas à commenter ou a supprimer des
fonctions non utilisées.
4.1) commentez les lignes inutiles, supprimez-les après avoir vérifié
qu'elles ne servaient à rien dans le fichier courant.
4.2) En ayant travaillé sur les exports, j'ai cassé l'URL associé aux
inventeurs : il convient de rajouter un espace entre le NomPrénom de
l'inventeur pour que celui-ci fonctionne. réparez ceci (et propagez la
réparation à tous les P2N* traitant des inventeurs).
4.3)Vous devrez pour ces réseaux rajouter aux nœuds du graphe gephi
remplacer le contenu de la propriété weight par une propriété des
réseaux pertinente pour leur compréhension et analyse. Par exemple, pour
le réseau des inventeurs ce pourrait être :
- le nombre de citations d'un inventeur calculé comme la somme des
citations des brevets auxquels il a participé,
- le nombre de collaborateurs qu'il a eu dans cet univers brevets
- le nombre d'entreprises pour lesquelles il a travaillé...
a) construire l'un d'entre eux,
b) construire les trois,
c) Bonus: (l'export gexf de networkx ne fonctionnant pas j'ai du hacker
l'entête pour que le réseau ne fasse pas d'erreur à l'ouverture par
Gephi. Dès lors que vous rajoutez une propriété dans le graphe, cette
en-tête doit être mise à jour en conséquence : en gros la générer et
faire planter, l'éditer à la main pour qu'elle fonctionne, puis
l'injecter dans le python pour qu'il l'écrire correctement)...
5) toute amélioration autre (CSS, HTML) sera considérée comme bonus.

-----------------------------------------------------------------------------------------------
------------------------------------  Réponses  -----------------------------------------------
1) et 2) ok
>-------------------------------------------------<
>-------------------------------------------------<
3) La version Patent2net compilée:
Corrections à faire dans le dossier distW32 hébergé sur github:
*On modifie les noms:
distW32 devient distWE32
patent2Net2 devient Patent2Net

**On ajoute cles-epo.txt avec le login et la clé 
Comment créer cles-epo.txt?
=>écrire en haut de page : Consumer Key,Consumer Secret Key 
Comment obtenir Consumer Key et Consumer Secret Key ?
=> inscription sur http://www.epo.org/searching/free/ops_fr.html
création d'un compte en bas de page
A-se loger et faire add new app : PatentToNet
B-on sélectionne Patent2net et on obtient les clef de l'application :
C-on  crée un fichier cles-epo.txt avec un éditeur par exemple notepad

***ouvrir requete.cql et mettre à jour la requête:
-----
#insert below your request in cql format as done in the example
#insert also a compliant name (no space or special characters) for 
the "patents universe" corresponding to the request
request: "foie gras"
DataDirectory: FoieGras
-----
La requête se fait sur "foie gras": le fichier à lancer n'est pas compile.bat mais CollectETraite.bat et on obtient les données.

>-------------------------------------------------<
>-------------------------------------------------<
4)
4.0) et 4.1)
Impossible de réaliser la demande telle quelle:
A-Corrections à faire dans le dossier development:

==========>Première étape:
*ajouter dans le dossier le fichier cles-epo.txt avec le login et la clé 
*ouvrir requete.cql et mettre à jour la requête si ce n'est déjà fait:

#insert below your request in cql format as done in the example
#insert also a compliant name (no space or special characters) for 
the "patents universe" corresponding to the request
request: "foie gras"
DataDirectory: FoieGras

==========>Deuxième étape avec spyder et la console python:
*Dans OPSGatherPatentsv2:
l 32 remplacer fic = open('..//cles-epo.txt', 'r')
par fic = open('cles-epo.txt', 'r')
l 77 remplacer with open("..//Requete.cql", "r") as fic: par 
with open("requete.cql", "r") as fic:
l 314 remplacer FormateExport.exe=FormateExport.py

**dans FormateExport.py
l 178  remplacer Modele.html= ModeleFamilleDist.html
on doit avoir: Modele = "ModeleFamilleDist.html"
l 228 remplacer  Pivot.html= PivotDist.html
on doit avoir ModelePivot = "PivotDist.html"

***dans formateEXportFamilies.py
l  187  remplacer ModeleFamille.html=ModeleFamilleDist.html
on doit avoir Modele = "ModeleFamilleDist.html"
l 221 remplacer Pivot.html=PivotDist.html

****dans le fichier P2N-Authors.py
l 21 with open("..//Requete.cql", "r") as fic:doit être remplacé
par with open("requete.cql", "r") as fic:
on remplace tous les .exe par .py l 596 à l 601

*****dans le fichier P2N-Applicants.py
l 21 with open("..//Requete.cql", "r") as fic:doit être remplacé
par with open("requete.cql", "r") as fic:
idem dans P2N-ApplicantsCrossTech.py; dans tous les fichiers P2N qui ont la ligne 21.

Une fois que c'est réalisé, on lance : OPSGatherPatentsv2.py dans la console ...
Bug: Impossible de lancer P2N-AuthorsApplicants.py tel quel
Solution:
l 20 ndf= sys.argv[1] ne marche pas, on le met en commentaire.

et ajout de:
#On récupère la requête et les noms des fichiers de travail
with open("requete.cql", "r") as fic:
    contenu = fic.readlines()
    for lig in contenu:
      
            if lig.count('request:')>0:
                requete=lig.split(':')[1].strip()
            if lig.count('DataDirectory:')>0:
                ndf = lig.split(':')[1].strip()
*idem dans PN2-CountryCrossTech.py
*idem dans P2N-Families.py
*idem dans P2N-FamiliesHierarc.py
*idem dans P2N-InventorCrossTech.py
*idem dans P2N-V5.py


Test de lancement: On lance OPSGAtherPatentsV2.py , on obtient les données sauf les réseaux gephi.

>-------------------------------------------------<
On obtient les réseaux gephi un par un en lançant les fichiers P2N-nomdureseau.py les uns après les autres.
Bug pour dans P2N-Families.py et P2N-FamiliesHierarc.py avec le fichier OPS2NetUtils2.py, que je laisserai de côté pour le moment car non indiqué dans la consigne.
>-------------------------------------------------<

==========> Troisième étape:
Objectif: nettoyage et bibliothèque de fonctions pour les fichiers P2N-nomdureseau.py exceptés P2N-Families.py et P2N-FamiliesHierarc.py 

Les fonctions communes aux fichiers:

   def ExtraitMinDate(noeud):
        if noeud.has_key('time'):
            for i in noeud['time']:
                mini = 3000
                if i[1] < mini:
                    mini = i[1]
        else:
            mini = dateDujour
        return mini
    
    def getStatus2(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                return Brev['portee']
        return ''
    def getStatus(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                if isinstance(Brev['status'], list):
                    if len(Brev['status']) == 1:
                        if isinstance(Brev['status'][0], list):
                            if len(Brev['status'][0]) == 1:
                                return Brev['status'][0][0]
                            else:
                                return Brev['status'][0] #have to deal with list and attributes....}
                        else:
                            return Brev['status'][0]
                    else:
                        Brev['status'][0]
                return Brev['status']
        return 'NA'
    def getClassif(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                return Brev['classification']
        return 'NA'
    
    def getCitations(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                if Brev.has_key('citations'):
                    return Brev['citations']
                else:
                    return 0
        return 0
    
    def getFamilyLenght(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                if Brev.has_key('family lenght'):
                    return Brev['family lenght']
                else:
                    return 0
        return 0
        
    def getPrior(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                return Brev['prior']
        return ''
    
    def getActiveIndicator(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                return Brev['priority-active-indicator']
        return 0
    
    def getRepresentative(noeud, listeBrevet):
        for Brev in listeBrevet:
            if Brev['label'] == noeud:
                return Brev['representative']
        return 0

Création du fichier : P2N-Biblio.py probleme de syntaxe impossible de mettre un tiret
donc création du fichier P2NBiblio.py
(=>ligne à ajouter dans tous les fichiers P2N-nomduréseau.py, from P2NBiblio import *
dans lequel on met les fonctions.

==========> Quatrième étape:
Tester tous les scripts P2N-nomduréseau.py une fois la bibliothèque faite:

P2N-V5.py: ok fichier FoieGras.gexf
-----
P2N-InventorCrossTech.py :ok fichier FoieGras_InventorsCrossTech.gexf
-----
P2N-FamiliesHierarc.py:pb avec OPS2NetUtils2.

  File "OPS2NetUtils2.py", line 175, in ExtractClassificationSimple
    Resultat['IPCR1']=data[0]
IndexError: string index out of range
-----
P2N-Families.py:pb idem
-----
P2N-CountryCrossTech.py:ok fichier FoieGras_CountryCrossTechFoieGras.gexf
-----
P2N-AuthorsApplicants.py:ok fichier FoieGras_InventorsApplicants.gexf
-----
P2N-Authors.py: il faut le lancer en premier car il lance les autres reseaux
S'il n'est pas lancé en premier on a des erreurs car les fichiers sont déjà existants.
le problème revient donc:
pb avec OPS2NetUtils2.

  File "OPS2NetUtils2.py", line 175, in ExtractClassificationSimple
    Resultat['IPCR1']=data[0]
IndexError: string index out of range
deuxième teste je mets en commentaire les dernieres ligne qui lance les autres réseaux.
Pas de probleme ça marche, j'obtiens le fichier : FoieGras_Inventors.gexf
-----
P2N-ApplicantsCrossTech.py:problème
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Python27\lib\site-packages\spyderlib\widgets\externalshell\sitecustomize.py", line 540, in runfile
    execfile(filename, namespace)
  File "C:/MESPROGS/Patent2net/Development/P2N-ApplicantsCrossTech.py", line 403, in <module>
    G.node[ListeNoeuds.index(noeud)]['category'] = attr['label']
KeyError: 'label'
>>> 
-----
P2N-Applicants.py:ok fichier FoieGras_Applicants.gexf
Conclusion des tests,
* il y a un problème avec OPS2NetUtils2.py dans la fonction:
ExtractClassificationSimple l 162 ce qui fait bugger P2N-Families.py et P2N-FamiliesHierarc.py
** il y a un problème avec P2N-ApplicantsCrossTech.py

Pendant les phases de test j'ai nettoyé en partie tous les "restes" de scripts qui ont été ensuite regroupé dans les bibliothéques.
J'ai pas eu le temps de régler les deux derniers problèmes et ils n'étaient pas nommés dans la consigne.
>-------------------------------------------------<
>-------------------------------------------------<

4.2) En ayant travaillé sur les exports, j'ai cassé l'URL associé aux
inventeurs : il convient de rajouter un espace entre le NomPrénom de
l'inventeur pour que celui-ci fonctionne. réparez ceci (et propagez la
réparation à tous les P2N* traitant des inventeurs).
Après debogage, et différent tests(des print ça et là), sachant que en deboggage python a du mal a appelé les bibliothéques fabriquées soient-même et n'a pas cessé de planter. 

Le problème vient de la fonction FormateGephi dans le fichier OPS2NetUtils2.py
il faut enlever la ligne 428
On nettoie le fichier OPS2NetUtils2.py car les focntions formate et formate2 ainsi que celles qui les appellent sont inutiles.
Je vais héberger les scripts avec mes corrections.