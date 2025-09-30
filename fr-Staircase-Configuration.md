# Minuterie d'escalier

Le nœud **Minuterie d'escalier** reproduit le comportement d’un éclairage de cage d’escalier via KNX. Lorsqu’un front actif arrive sur la GA d’impulsion, l’éclairage est forcé à ON, un compte à rebours démarre et un avertissement facultatif peut être envoyé avant l’extinction. Le nœud gère également l’override manuel, le blocage et l’émission d’événements dans le flow Node-RED.

## Adresses de groupe

| Rôle | Propriété | Remarques |
| -- | -- | -- |
| Impulsion | `GA impulsion` (`gaTrigger`) | Valeur 1 = démarrage/prolongation. Option pour que 0 arrête le cycle. |
| Sortie | `GA sortie` (`gaOutput`) | Commande l’actionneur (DPT 1.001 par défaut). |
| État | `GA état` (`gaStatus`) | Indique si la minuterie est active et si un préavis est en cours. |
| Override | `GA override` (`gaOverride`) | Maintient l’éclairage allumé et suspend la minuterie. |
| Blocage | `GA blocage` (`gaBlock`) | Inhibe les impulsions et peut couper la sortie. |

## Temporisation

* **Durée du minuteur** fixe la durée de base en secondes.
* **Nouvelle impulsion** : redémarre, prolonge ou ignore selon le mode choisi.
* **Valeur 0 annule** coupe immédiatement la lumière si activé.
* **En cas de blocage** : couper la sortie ou conserver l’état courant.

## Préavis

* *Basculer la GA d’état* – l’état change pour signaler le préavis.
* *Faire clignoter la sortie* – l’actionneur s’éteint puis se rallume pendant la durée définie.

## Événements

Avec *Émettre des événements*, le nœud publie des messages structurés (trigger, extend, prewarn, timeout, manual-off, override, block) contenant le temps restant ainsi que les drapeaux d’état, d’override et de blocage.

## Conseils

* Utilisez l’override pour les opérations de nettoyage ou d’entretien.
* Le blocage est utile pour neutraliser temporairement l’automatisme.
* Le clignotement ne convient qu’aux actionneurs supportant des commutations rapides.
