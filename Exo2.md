# Exo2 - Apache Wordpress

* Laissez vous guider par les commentaires de `exo2/exo2.yml`

* Une fois tout fait, factoriser la variable `wp_db_pass` présente à 2 endroits dans le playbook, en la remontant dans un fichier de variables de groups sous le répertoire `group_vars/`

* Au lieu d'utiliser une valeur en dur pour `wp_db_pass`, remplacer la valeur par un appel sur [lookup password](http://docs.ansible.com/ansible/playbooks_lookups.html#the-password-lookup) pour générer un mot de passe.