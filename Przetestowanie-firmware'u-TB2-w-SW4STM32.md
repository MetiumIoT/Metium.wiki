kroki do wykonania:
1. w folderze STM_geofon\tb2\TB2-SW4STM32 otworzyć TB2-SW4STM32.ioc w STM32CubeMX
2. wybrać Project->Generate Code w celu wygenerowania przez program odpowiednich bibliotek zgodnie z konfiguracją (chyba nie ma potrzeby przechowywania ich w repozytorium)
3. otworzyć SW4STM32, następnie: File->Open Projects From Filesystem
4. wybrać ścieżkę do folderu projektu, upewnić się, że projekt o odpowiedniej nazwie jest zaznaczony; Finish.
5. skompilować projekt
6. Run->Run Configuration->Ac6 STM32 Debugging->Search Project->wybrać dostępny plik .elf
7. W zakładce Debugger->configuration script->show generator options->Mode setup->Software system reset
8. Apply, Run. przy odpowiednim podłączeniu programatora, projekt powinien wgrać się na płytkę. Przy następnych uruchomieniach wystarczy Run->Run.