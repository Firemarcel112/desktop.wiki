Beim hinzufügen einer App ist folgendes zu beachten, dass alles problemlos funktioniert:

Files die geändert werden müssen:

**/system/v1/templates/taskbar.php **

[Hinzufügen der App in die Taskleiste]

![app in Taskleiste hinzufügen](https://media.discordapp.net/attachments/880079844686327839/880079867734020146/unknown.png)

Folgendes muss geändert werden: 

onclick zum öffnen der App 

id mit Appnamen - WICHTIG: menu_app_AppName_

a id mit Appnamen - WICHTIG: menu_app_AppName

img mit Appnamen - wichtig app_Appname.png

id m_t_c[letzte nummer +1]





**/system/v1/desktop/index.php**

WICHTIG: 7 Apps in einer Leiste!

[Hinzufügen der App auf den Desktop]

![App hinzufügen Desktop](https://media.discordapp.net/attachments/880079844686327839/880080150790815764/unknown.png)

Folgendes muss geändert werden: 

onclick zum öffnen der App 

id mit Appnamen - WICHTIG: app_AppName_

a id mit Appnamen - WICHTIG: app_AppName

img mit Appnamen - wichtig app_Appname.png

id t_c[letzte nummer +1]




***

onclick function erstellen in

/system/v1/_system/apps.js/

![Onclick windowLocation](https://media.discordapp.net/attachments/880079844686327839/880080883477020755/unknown.png)

theme support 

/prio_system/theme_config/

![Theme config bearbeiten](https://cdn.discordapp.com/attachments/880079844686327839/880080459332202606/unknown.png)



