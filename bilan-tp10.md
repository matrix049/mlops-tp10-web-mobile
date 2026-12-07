# TP10 - Bilan
Parcours mobile : React Native        Appareil : navigateur (Expo web, Edge, port 8081)

## Contrat (etape 3)
| Champ envoye | Type  | Bornes          |   | Champ renvoye  | Type  |
|--------------|-------|-----------------|---|----------------|-------|
| montant      | float | > 0 et <= 1e6   |   | fraude         | bool  |
| anciennete   | int   | 0 a 600 (mois)  |   | probabilite    | float |
| freq_24h     | int   | 0 a 500         |   | version_modele | str   |
| nuit         | int   | 0 ou 1          |   | id_requete     | str   |
Champ en plus refuse (422). Codes : 200, 401 (cle), 422 (donnees), 429 (debit).

## Flask et Django (etapes 4 a 9)
| Test                      | Flask v1                     | Flask v2                       | Django                                              |
|---------------------------|------------------------------|--------------------------------|-----------------------------------------------------|
| Mme Benali                | Fraude probable 0.8899       | Fraude probable 0.8899         | Fraude probable 0,8899 (ref 0b088564)               |
| montant = -5              | Transaction normale 0.0011 ! | Valeur hors bornes : montant   | refuse par le formulaire (>= 0.01), pas d'appel API |
| API arretee               | (sans objet)                 | (sans objet)                   | Service de prediction indisponible, reessayez plus tard. |

## Plan de tests (etape 17)
| # | Test                  | Message attendu                         | Obtenu                                                        | Capture |
|---|-----------------------|-----------------------------------------|---------------------------------------------------------------|---------|
| 1 | Mme Benali            | verdict, 0.8899, version, reference     | Fraude probable, 0.8899, modele 1.0.0, ref. 07903af7          | capture6_test1 |
| 2 | montant = -5          | Donnees saisies invalides.              | Donnees saisies invalides. (API : 422)                        | capture6_test2 |
| 3 | mauvaise cle          | Application non autorisee.              | Application non autorisee. (API : 401)                        | capture6_test3 |
| 4 | conteneur arrete      | Pas de connexion / Service indisponible | App : Pas de connexion au service. / Django : Service de prediction indisponible | capture6_test4 |
| 5 | API muette            | Le service ne repond pas, reessayez.    | Le service ne repond pas, reessayez. (bouton grise 8,6 s)     | capture6_test5 |
| 6 | sans CORS (web)       | Pas de connexion au service.            | Pas de connexion au service. + "blocked by CORS policy", OPTIONS 400 | capture6_test6 |
| 7 | Django, montant -5    | refuse, aucune ligne dans le journal    | Assurez-vous que cette valeur est superieure ou egale a 0.01. / 0 ligne | capture6_test7 |
| 8 | mode avion (tel.)     | Pas de connexion au service.            | non fait (pas de telephone, parcours navigateur)              | -       |

## Trace (etape 16)
Reference application : 07903af7  Reference Django : ed9effe5
Lignes du journal (docker logs fraude-tp10) :
    INFO:     172.17.0.1:46686 - "OPTIONS /v1/predict HTTP/1.1" 200 OK
    2026-12-07 15:38:49,148 INFO prediction id=07903af7 version=1.0.0 proba=0.8899 duree_ms=65.0
    INFO:     172.17.0.1:46686 - "POST /v1/predict HTTP/1.1" 200 OK
    2026-12-07 15:38:53,628 INFO prediction id=ed9effe5 version=1.0.0 proba=0.8899 duree_ms=43.3
    INFO:     172.17.0.1:39408 - "POST /v1/predict HTTP/1.1" 200 OK
(pas de ligne OPTIONS avant la prediction Django : appel de serveur a serveur)
