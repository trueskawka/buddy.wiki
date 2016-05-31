### Wstęp ###

1. Odpalcie terminal

* cmd+spacja (odpala Spotlight)

* wyszukajcie terminal

2. Przenieście się do folderu, gdzie macie projekt buddy (najprawdopodobniej `cd Documents/buddy`)

### Instalacja Vagranta ###

1. W pierwszym kroku zainstalujcie homebrew, jeśli jeszcze nie macie:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
`

2. Zainstalujcie VirtualBox 

`brew cask install virtualbox`

3. Zainstalujcie Vagrant

`brew cask install vagrant`

(4.) Opcjonalnie zainstalujcie sobie Vagrant-Manager

`brew cask install vagrant-manager`

_źródła_:

* [homebrew](http://brew.sh)

* [Mac setup guide (Vagrant)](http://sourabhbajaj.com/mac-setup/Vagrant/README.html)

### Instalacja Ansible ###

Zanim zaczniecie działać z Vagrantem, doinstalujcie sobie poprzez terminal Ansible:

`brew install ansible`

### Forwardowanie portów ###
(nic strasznego)

Maszyna wirtualna uruchamia projekt na adresie wewnątrz Vagranta, stąd musicie się upewnić, że macie ustawione port forwarding w pliku Vagrantfile. Otwórzcie go w jakimś edytorze, domyślnie otwiera się w TextEdit i spokojnie wystarczy.

Odpowiednia linijka to (obecnie możecie mieć ją wykomentowaną, z guest: 80):

`config.vm.network "forwarded_port", guest: 8000, host: 8080`

### Odpalenie projektu ###

Po kolei wpiszcie w terminalu komendy:

1 `vagrant up`

2 `vagrant ssh`

3 `source ~/venv/bin/activate`

4 `cd workspace/buddy/`

5 `cp local_settings.py.dist local_settings.py`

6 `./manage.py migrate`

7 `./manage.py runserver 0.0.0.0:8000`

Projekt będzie widoczny w przeglądarce pod adresem localhost:8080 (jeżeli w Vagrantfile macie inny numer portu host, to będzie pod adresem localhost:[wasz_numer_portu]).