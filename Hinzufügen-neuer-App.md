Beim hinzufügen einer App ist folgendes zu beachten, dass alles problemlos funktioniert:

Files die geändert werden müssen:

**/system/v1/templates/taskbar.php **

[Hinzufügen der App in die Taskleiste]

`<div onclick="o_number()" id="menu_app_number_" class="m_app_hover">`
            `<a id="menu_number"><img  class="m_appimg" src="/../system/v1/standardbilder/apps/app_guessmynumber.png"><p id="m_t_c3" class="m_app_desc">Nummer erraten</p></a>`
        `</div>`

Folgendes muss geändert werden: 

onclick zum öffnen der App 

id mit Appnamen - WICHTIG: menu_app_AppName_

a id mit Appnamen - WICHTIG: menu_app_AppName

img mit Appnamen - wichtig app_Appname.png

id m_t_c[letzte nummer +1]





**/system/v1/desktop/index.php**

WICHTIG: 7 Apps in einer Leiste!

[Hinzufügen der App auf den Desktop]

`<div onclick="o_number()" id="app_number_" class="app_hover">`
            `<a id="app_number"><img  class="m_appimg" src="/../system/v1/standardbilder/apps/app_guessmynumber.png"><p id="t_c3" class="m_app_desc">Nummer erraten</p></a>`
        `</div>`

Folgendes muss geändert werden: 

onclick zum öffnen der App 

id mit Appnamen - WICHTIG: app_AppName_

a id mit Appnamen - WICHTIG: app_AppName

img mit Appnamen - wichtig app_Appname.png

id t_c[letzte nummer +1]




***

onclick function erstellen in

/system/v1/_system/apps.js/

theme support 

/prio_system/theme_config/
