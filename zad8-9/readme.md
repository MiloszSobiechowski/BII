
kontenery:
docker compose up -d --build
docker compose ps
docker compose logs

sprawdzenie fingerprinty:
docker compose exec fileserver ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
docker compose exec backup ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
Porównaj je z fingerprintami wyświetlanymi przez klienta SSH przed zaakceptowaniem połączenia.


SFTP
echo "Test SFTP" > test.txt
sftp -P 12345 -i keys/student1 student1@localhost
Polecenia w konsoli SFTP:
cd /upload
put test.txt
ls
get test.txt pobrany.txt
bye

RSYNC
mkdir -p backup_me
echo "Test kopii zapasowej" > backup_me/kopia.txt
rsync -av --no-perms -e "ssh -p 12346 -i keys/student1 -o IdentitiesOnly=yes" ./backup_me/ student2@localhost:./



Zabezpieczenia SSH
Parametr	Wartość
AuthenticationMethods	publickey
PubkeyAuthentication	yes
PasswordAuthentication	no
KbdInteractiveAuthentication	no
PermitEmptyPasswords	no
PermitRootLogin	no
MaxAuthTries	3
LoginGraceTime	30 sekund
StrictModes	yes
AllowTcpForwarding	no
AllowAgentForwarding	no
X11Forwarding	no
PermitTunnel	no
PermitUserEnvironment	no
DisableForwarding	yes
PermitTTY	no


Dodatkowo AllowUsers ogranicza dostęp do dedykowanego użytkownika danej usługi. Konta otrzymują losowe hasła podczas budowania obrazu, jednak logowanie hasłem przez SSH jest wyłączone. Konfiguracja jest sprawdzana poleceniem sshd -t przed uruchomieniem serwera.
8. Testy bezpieczeństwa

Test	                                    Wynik

Logowanie kluczem SSH	                    Poprawne
Logowanie hasłem	                        Zablokowane
Logowanie jako root	                        Zablokowane
Dostęp do powłoki SSH	                    Zablokowany
Port forwarding	                            Zablokowany
Przesyłanie i pobieranie plików SFTP	    Poprawne
Zapis poza katalogiem upload w SFTP	        Zablokowany
Synchronizacja RSYNC	                    Poprawna
Synchronizacja zmienionych plików	        Poprawna
Trwałość danych po odtworzeniu kontenerów	Potwierdzona
Trwałość fingerprintów	                    Potwierdzona


Pozostałe ustawienia zabezpieczeń zweryfikowano za pomocą sshd -T:
docker compose exec fileserver sshd -T
docker compose exec backup sshd -T
Test trwałości danych i kluczy
Sprawdź fingerprinty przed oraz po wykonaniu:
docker compose down
docker compose up -d
Fingerprinty bedą identyczne:
sudo ls -l data/upload
sudo ls -l data/backup

Zatrzymanie 
docker compose down



Przesłanie pliku SFTP (PUT)
echo "Witaj na serwerze" > pokaz.txt

Połączenie z SFTP:
sftp -P 12345 -i keys/student1 student1@localhost

cd /upload
put pokaz.txt
ls

Pobranie pliku SFTP (GET)
get pokaz.txt pokaz_pobrany.txt
bye
cat pokaz_pobrany.txt


RSYNC
mkdir -p backup_me
echo "Pierwszy plik" > backup_me/pokaz1.txt
echo "Drugi plik" > backup_me/pokaz2.t

rsync -av --no-perms -e "ssh -p 12346 -i keys/student1 -o IdentitiesOnly=yes" ./backup_me/ student2@localhost:./

sudo ls -l data/backup

echo "Nowa zawartosc" >> backup_me/pokaz1.txt

rsync -av --no-perms -e "ssh -p 12346 -i keys/student1 -o IdentitiesOnly=yes" ./backup_me/ student2@localhost:./


blokada ssh
ssh -p 12345 -i keys/student1 student1@localhost

blokada root 
ssh -p 12345 -i keys/student1 root@localhost

Blokada logowania hasłem
ssh -p 12345 -o PubkeyAuthentication=no -o PreferredAuthentications=password student1@localhost

Blokada port forwarding
ssh -p 12345 -i keys/student1 -W localhost:22 student1@localhost



Ograniczenie katalogów – ChrootDirectory
sftp -P 12345 -i keys/student1 student1@localhost

cd /
ls
cd /etc
mkdir test
cd /upload
mkdir dozwolony
ls
rmdir dozwolony
bye



Trwałość danych i fingerprintów
Przed usunięciem kontenerów
sudo ls -l data/upload
sudo ls -l data/backup

Sprawdź fingerprinty:
docker compose exec fileserver ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

docker compose exec backup ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

Usuń i ponownie utwórz kontenery
docker compose down
docker compose up -d