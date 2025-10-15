# system-ksi-gowy-magazyn.py
konto = 0
magazyn = {
    "rower": {"cena": 1000, "ilosc": 2},
    "hulajnoga": {"cena": 500, "ilosc": 3},
    "rolki": {"cena": 300, "ilosc": 5}
}
historia = []

print("""
Dostępne komendy:
  saldo      (Zmień stan konta)
  sprzedaż   (Sprzedaj produkt z magazynu)
  zakup      (Kup produkt do magazynu)
  konto      (Pokaż stan konta)
  lista      (Pokaż stan całego magazynu)
  magazyn    (Pokaż stan konkretnego produktu)
  przegląd   (Przegląd operacji)
  koniec     (Zakończ program)
""")

while True:
    komenda = input("\nPodaj komendę: ")

    if komenda == "koniec":
        print("Zamykanie programu.")
        break

    elif komenda == "saldo":
        kwota = input("Podaj kwotę (może być ujemna): ")
        if kwota.startswith("-") and kwota[1:].isdigit():
            konto += int(kwota)
            historia.append("saldo " + kwota)
        elif kwota.isdigit():
            konto += int(kwota)
            historia.append("saldo " + kwota)
        else:
            print("Błąd: Podano nieprawidłową wartość.")

    elif komenda == "sprzedaż":
        produkt = input("Nazwa produktu: ")
        cena = input("Cena sprzedaży: ")
        ilosc = input("Liczba sztuk: ")

        if cena.isdigit() and ilosc.isdigit():
            cena = int(cena)
            ilosc = int(ilosc)

            if produkt in magazyn and magazyn[produkt]["ilosc"] >= ilosc:
                magazyn[produkt]["ilosc"] -= ilosc
                konto += cena * ilosc
                historia.append("sprzedaż " + produkt + " " + str(cena) + " " + str(ilosc))
                print("Sprzedano", ilosc, "szt. produktu", produkt, "za", cena * ilosc, "zł.")
            else:
                print("Błąd: Produkt nie istnieje w magazynie lub zbyt mała ilość.")
        else:
            print("Błąd: Cena i ilość muszą być liczbami całkowitymi.")

    elif komenda == "zakup":
        produkt = input("Nazwa produktu: ")
        cena = input("Cena zakupu: ")
        ilosc = input("Liczba sztuk: ")

        if cena.isdigit() and ilosc.isdigit():
            cena = int(cena)
            ilosc = int(ilosc)
            koszt = cena * ilosc

            if konto >= koszt:
                konto -= koszt
                if produkt in magazyn:
                    magazyn[produkt]["ilosc"] += ilosc
                    magazyn[produkt]["cena"] = cena
                else:
                    magazyn[produkt] = {"cena": cena, "ilosc": ilosc}
                historia.append("zakup " + produkt + " " + str(cena) + " " + str(ilosc))
                print("Zakupiono", ilosc, "szt. produktu", produkt, "za", koszt, "zł.")
            else:
                print("Błąd: Niewystarczające środki na koncie.")
        else:
            print("Błąd: Cena i ilość muszą być liczbami całkowitymi.")

    elif komenda == "konto":
        print("Aktualne saldo konta:", konto, "zł.")

    elif komenda == "lista":
        print("Stan magazynu:")
        if len(magazyn) == 0:
            print("Magazyn jest pusty.")
        else:
            for produkt in magazyn:
                dane = magazyn[produkt]
                print(produkt + ":", dane["ilosc"], "szt. po", dane["cena"], "zł")

    elif komenda == "magazyn":
        produkt = input("Podaj nazwę produktu: ")
        if produkt in magazyn:
            dane = magazyn[produkt]
            print(produkt + ":", dane["ilosc"], "szt. po", dane["cena"], "zł")
        else:
            print("Produkt nie istnieje w magazynie.")

    elif komenda == "przegląd":
        od = input("Podaj indeks początkowy (Enter = od początku): ")
        do = input("Podaj indeks końcowy (Enter = do końca): ")

        if od == "":
            od_index = 0
        elif od.isdigit():
            od_index = int(od)
        else:
            print("Błąd: Nieprawidłowy indeks początkowy.")
            continue

        if do == "":
            do_index = len(historia)
        elif do.isdigit():
            do_index = int(do)
        else:
            print("Błąd: Nieprawidłowy indeks końcowy.")
            continue

        if od_index < 0 or do_index > len(historia) or od_index > do_index:
            print("Błąd zakresu. Liczba operacji:", len(historia))
        else:
            for i in range(od_index, do_index):
                print(str(i) + ":", historia[i])

    else:
        print("Nieznana komenda.")
