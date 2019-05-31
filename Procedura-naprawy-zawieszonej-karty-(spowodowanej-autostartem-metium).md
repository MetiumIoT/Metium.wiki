# Procedura naprawy zawieszonej karty (spowodowanej autostartem metium)

1. Podłączyć do komputera z systemem linux kartę pamięci
2. Na partycji rootfs są zapisane wszystkie pliki systemowe. Należy ją zamontować jeśli nie zrobi się to automatycznie.
3. Odszukać plik /etc/rc.local
4. Zakomentować (z uprawienieniami root) linię dotyczącą startu metium:
#/bat/irstart
5. Zapisać zmiany i podłączyć kartę do RasPi