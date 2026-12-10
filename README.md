# Cijene — dashboard

Stranica za upravljanje cijenama (okvir, min. boravak, posebni periodi, slanje u Rentlio).

Ovaj repo sadrži samo stranicu. Podaci i postavke su u privatnom repou `pricing-engine`. Stranica ih čita i mijenja preko GitHub API-ja, s fine-grained tokenom koji se unosi jednom po uređaju i čuva samo u tom browseru.

Lokalni test (bez upisivanja): `index.html?local=1`. Folder `pricing-engine` mora biti pored ovog foldera.
