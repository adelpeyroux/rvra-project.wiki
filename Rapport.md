# Rapport RVRA - ReactCamera

## Introduction

Notre projet se base sur le principe de la [ReacTable ](http://reactable.com).

<figure>
 <center>
  <img src="http://reactable.com/wp-content/uploads/2014/12/reactable-museum-exhibitons-2.png" alt="reactable"><br />
  <figcaption>Reactable, image issue du site officiel http://reactable.com</figcaption>
 </center>
</figure>

La ReacTable est une table tactile permettant, à l'aide de différents nœuds, de générer du son. Il existe une multitude de nœuds différents selon les sons que l'on souhaite obtenir:
- Nœud de synthèse sonore (génère des sinusoïdes)
- Nœud de traitement du signal (filtre, synthèse AM, synthèse FM)
- etc.

Notre projet est de reproduire son fonctionnement à l'aide d'une simple caméra et de marqueur [Aruco](https://docs.opencv.org/3.1.0/d5/dae/tutorial_aruco_detection.html). Vous trouverez également une liste des marqueurs utilisés [ici](https://github.com/adelpeyroux/rvra-project/tree/master/markers).

Les objectifs attendus:
- détecter des marqueurs Aruco et les identifier
- Générer un résultat sonore en fonction des marqueurs utilisés
- Visualiser les liaisons entre les marqueurs pour simplifier la manipulation

## Réalisation

Dans ce projet, nous allons utiliser un nombre limité de types de marqueur:
- Les sources : 
  - Sinusoïde "Si"
  - Square "Sq"
  - Saw "Sa"
  - Triangle "T"
  - Lecture de fichiers sonores "F0, F1, F2, F3"
  - Noise "R"
  - Numérique "N"

- Les filtres : 
  - AM "A"
  - FM "F"
  - Add "+"

### Traitement des marqueurs

Tout d'abord, voici les marqueurs que nous utilisons:

<table>
<tr>
<td>
[[ressources/imgs/IMG_6494.JPG]]
</td>
<td>
[[ressources/imgs/IMG_6495.JPG]]
</td>
<td>
[[ressources/imgs/IMG_6492.JPG]]
</td>
</tr>
</table>

Nous les avons collés directement sur des cubes pour éviter de les masquer lors de la manipulation.

Nous utilisons Aruco et OpenCV pour permettre de repérer ces marqueurs. Aruco nous renvoie une structure de données contenant l'orientation du marqueur, sa position et son identifiant.

À partir de ces informations, nous avons choisi de créer un graphe dont la racine commence au centre de l'affichage.
Un noeud source ne peut pas avoir de parent, un noeud interne peut n'avoir n parents et n fils.
Pour générer les liaisons de notre graphe, nous avons opté pour des liaisons par proximité.

``` c++
// sources : tableau contenant toutes les sources
// effects : tableau contenant tous les noeuds d'effet.
for (int id : sources) {
	Node current(_markers[id], id, time);
	Node tmp;
	bool find;
	do {
		find = FindProximity(current, effects, tmp); // retourne si un noeud est entre le noeud actuel et le centre, s'il y a un noeud alors il est stocké dans tmp
		if (find) {
			AddEdge(current.GetMarkerIndex(), tmp.GetMarkerIndex());
			tmp.AddInput(current);
			current = tmp;
			find = false;
		}
	} while (find);
	AddEdge(current.GetMarkerIndex(), _root.GetMarkerIndex());

	_root.AddInput(current);
}
```

Voici une capture d’écran d'un graph généré.

<center>
[[ressources/imgs/lot-of-markers.png]]
</center>

Un des problèmes les plus importants dans cette partie fut de gérer les disparitions des marqueurs dus à la qualité de la caméra. En effet, de temps en temps avec les changements de luminosité, ARUCO n'arrive plus à détecter un marqueur ce phénomène ne dure qu'un bref instant. Pour contrer ce problème, nous avons mis en place une rémanence de chaque marqueur dans le temps. Cela signifie que si un marqueur disparaît de l'écran il faut attendre un bref instant avant qu'il soit supprimé du graphe. Ce principe évite donc la suppression et réapparition soudaine des marqueurs.



### Génération des sons

Nous devons générer une sortie sonore à partir des différents éléments du graphe. Tout d'abord nous allons commencer par détailler les actions de chaque noeud.

Qu'est-ce qu'une source ?

Une source est un noeud qui va générer un signal sonore caractérisé par son type (un tableau qui sera transmis directement à la carte son).

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <mi>amplitude</mi>
  <mo>&#x2217;<!-- ∗ --></mo>
  <mi>sin</mi>
  <mo stretchy="false">(</mo>
  <mn>2</mn>
  <mo>&#x2217;<!-- ∗ --></mo>
  <mi>frequence</mi>
  <mo>&#x2217;<!-- ∗ --></mo>
  <mi>&#x03C0;<!-- π --></mi>
  <mo>&#x2217;<!-- ∗ --></mo>
  <mi>temps</mi>
  <mo>+</mo>
  <mo>phase</mo>
  <mo stretchy="false">)</mo>
</math>

Avec les paramètres qui varient selon l'orientation des marqueurs.

Pour les différents effets, nous avons réutilisé les formules apprises en traitement du son, en les adaptant à notre problème. (voir le cours [ici](http://dept-info.labri.fr/~mrobine/TSMA/Synthese_Sonore/syntheseNL/Cours_synthese_modulation.pdf))

Nous sommes tombés sur deux problèmes majeurs dans cette partie :
- le temps de génération (44100 échantillons par seconde).
- le suivi de phase.

#### temps de synthèse sonore

Pour obtenir un son fluide, il nous faut générer 44100 échantillons par seconde.
Dans notre première implémentation, les parties (reconnaissance, génération du graph, la synthèse du son) s'exécutaient dans le même thread, cette version ne permettait pas d'obtenir le nombre d'échantillons voulus. Pour résoudre ce problème, nous avons choisi d'exécuter la partie synthèse sonore dans un thread indépendant.

#### le suivi de phase

Lorsque le suivi de phase n'est pas respecté, nous pouvons constater des clics dans le signal. Ce phénomène n'est pas agréable à l'utilisateur. Nous avons dû mettre en place se suivit de phase. Pour chaque source sonore, nous sauvegardons la phase pour permettre de générer le bon échantillon et ainsi éviter les clics dans le signal.


### Interface de visualisation

L'interface du projet a été vue comme une classe à part ayant ses propres paramètres, membres et méthodes. Au vu des technologies employées, il a été décidé d'utiliser OpenCV. Cette bibliothèque ayant déjà été utilisée pour l'acquisition vidéo. 

La classe peut être divisée en deux parties, l'affichage fixe et l'affichage dynamique. 

- La partie fixe correspond au nœud central vers lequel vont converger toutes les sources ainsi que la possibilité de segmenter notre écran, cette option n’est pas utilisée dans notre exemple, mais elle pourrait permettre à l’utilisateur de séparer virtuellement son espace de travail.
- La partie dynamique correspond à l’affichage des liaisons entre les marqueurs ainsi qu’à un affichage supplémentaire sur les marqueurs.

Sur l’ensemble de l’affichage, on peut également définir un niveau de transparence de l’interface. Cela nous permet, par exemple, de conserver un visuel de la réalité derrière la surimpression.

Les marqueurs quant à eux sont, pour le moment, représenté par un code couleur et un caractère en fonction de leur type.
- ROUGE : Sinusoïde, lecture d'un fichier sonore, saw, square, triangle.
- VERT : Noise.
- BLEU : Numérique.
- JAUNE : AM.
- MAGENTA : FM.
- CYAN : ADD.

 De plus, ils possèdent un cercle les entourant indiquant l’orientation du marqueur. Cette orientation permet de régler le paramètre associé au type de marqueur (par exemple la fréquence d’un oscillateur).

<table>
<tr>
<td>
[[ressources/imgs/vide.png]]
</td>
<td>
[[ressources/imgs/simple.png]]
</td>
<td>
[[ressources/imgs/lot-of-markers.png]]
</td>
</tr>
</table>

## Conclusion

Ce projet est fonctionnel en état et permet de produire des sons plus ou moins complexes.
Dans ce projet nous avons pu mettre en application à la fois les connaissances en RVRA, mais également des connaissances issues d'UE telles que le traitement du son. Il nous a permis de nous confronter aux applications temps réel avec les contraintes que cela implique.
 
Voici une vidéo montrant notre projet en action

[Lien vidéo github](https://github.com/adelpeyroux/rvra-project/blob/master/demo/demo.mp4)

[Lien vidéo navigateur](https://raw.githubusercontent.com/wiki/adelpeyroux/rvra-project/ressources/videos/demo.mp4)

<video width="320" height="240" controls>
 <source src="https://github.com/adelpeyroux/rvra-project/blob/master/demo/demo.mp4" type="video/mp4">
</video>


### Améliorations possibles

Nous avons pensé à diverses améliorations:
- modifier les liaisons entre les différents nœuds pour observer les sinusoïdes produites
- Obtenir un rendu directement sur la scène en utilisant un vidéo projecteur au lieu d'utiliser un écran externe
- Exporter l'affichage sur des lunettes de réalité augmentée et ainsi rajouter les liaisons directement