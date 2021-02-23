```
#!

https://www.rouming.cz/roumingXMLNew.php?action=[action][&json=0|1][&session=session][&token=token]
```


action:

**rouming (nebo nic) (S)**

Obrazky Roumingu

* [name] - zobrazi jen info o jednom objektu

**maso (S)**

Obrazky Masa

* [name] - zobrazi jen info o jednom objektu

**jokes**

 Vtipy

* [page] - stranka (delka stranky je 30)
* [type] - kategorie vtipu
* [deleted] - 0|1 (ne)zobrazit smazane vtipy

**randomJoke**

 Nahodny vtip

**randomJokes**

Nahodne vtipy

* [type] - kategorie vtipu

**videos (S)**

Videa

**gif (S)**

GIFy

**gifXXX (S)**

Maso GIFy

**comments**

Komentare

* object - id objektu s komentari

**forum**

Forum

* thread - id threadu

**forumThreads**

Seznam vlaken fora


(S) secure - kontrola nastaveni 18+ v uzivatelskem rozhrani



```
#!

https://www.rouming.cz/roumingXMLSecure.php?action=[action][&json=0|1][&session=session][&token=token]
```


action:

**login**

Login

* nick - username

* password - heslo (```nick+password``` v SHA)

**ping (L)**

Ping rozhrani

* session - session ziskana loginem

* token - token ziskany loginem

**check18plus (L)**

Info o nastaveni 18+

* session - session ziskana loginem

* token - token ziskany loginem

**like (L)**

Hlasovani libi

* session - session ziskana loginem

* token - token ziskany loginem

* type - typ obrazku (1 = Rouming, 2 = Maso)

* name - jmeno obrazku

**dislike (L)**

Hlasovani nelibi

* session - session ziskana loginem

* token - token ziskany loginem

* type - typ obrazku (1 = Rouming, 2 = Maso)

* name - jmeno obrazku

**favorite (L)**

Pridani do oblibenych

* session - session ziskana loginem

* token - token ziskany loginem

* type - typ obrazku (1 = Rouming, 2 = Maso)

* name - jmeno obrazku

**likes (L)**

Vypsani libi

* session - session ziskana loginem

* token - token ziskany loginem

* [type] - typ obrazku (1 = Rouming, 2 = Maso (nic=vse))

**dislikes (L)**

Vypsani nelibi

* session - session ziskana loginem

* token - token ziskany loginem

* [type] - typ obrazku (1 = Rouming, 2 = Maso (nic=vse))

**favorites (L)**

Vypsani oblibenych

* session - session ziskana loginem

* token - token ziskany loginem

* [type] - typ obrazku (1 = Rouming, 2 = Maso (nic=vse))

**Comment (L)**

Odeslani komentare

* session - session ziskana loginem

* token - token ziskany loginem

* object - id komentovaneho objektu

* message - text komentare (maximalne 512 znaku)


(L) - vyzaduje login