#include<iostream>
using namespace std;

struct Bicicleta
{
	int nrIdentificare;
	int durataUtilizare;
	int idStatie;
	int nrUtilizari;
	char* numeUtilizator;
};

struct ArboreBinar
{
	Bicicleta info;
	ArboreBinar* stanga;
	ArboreBinar* dreapta;
};

ArboreBinar* inserare(ArboreBinar* arb, Bicicleta bic)
{
	if (arb)
	{
		if (bic.nrIdentificare < arb->info.nrIdentificare)
			arb->stanga = inserare(arb->stanga, bic);
		else if (bic.nrIdentificare > arb->info.nrIdentificare)
			arb->dreapta = inserare(arb->dreapta, bic);
		else
			cout << "Numar de identificare existent!" << endl;
	}
	else
	{
		arb = new ArboreBinar;
		arb->info.nrIdentificare = bic.nrIdentificare;
		arb->info.durataUtilizare = bic.durataUtilizare;
		arb->info.idStatie = bic.idStatie;
		arb->info.nrUtilizari = bic.nrUtilizari;
		arb->info.numeUtilizator = new char[strlen(bic.numeUtilizator) + 1];
		strcpy(arb->info.numeUtilizator, bic.numeUtilizator);
		arb->stanga = NULL;
		arb->dreapta = NULL;
	}

	return arb;
}

void printareInordine(ArboreBinar* arbore)
{
	if (arbore)
	{
		printareInordine(arbore->stanga);

		//printare in fisier
		//fprintf(f, "Numar identificare: %d\n", arbore->info.nrIdentificare);
		//fprintf(f, "Durata utilizare: %d\n", arbore->info.durataUtilizare);
		//fprintf(f, "Id statie: %d\n", arbore->info.idStatie);
		//fprintf(f, "Numar utilizari: %d\n", arbore->info.nrUtilizari);
		//fprintf(f, "Nume utilizator: %s\n", arbore->info.numeUtilizator);
		//fprintf(f, "-----------------------\n");

		//printare pe ecran
		cout << "Numar identificare: " << arbore->info.nrIdentificare << endl;;
		cout << "Durata utilizare: " << arbore->info.durataUtilizare << endl;
		cout << "Id statie: " << arbore->info.idStatie << endl;
		cout << "Numar utilizari: " << arbore->info.nrUtilizari << endl;
		cout << "Nume utilizator: " << arbore->info.numeUtilizator << endl;
		cout << "---------------------------------------------" << endl;

		printareInordine(arbore->dreapta);
	}
}

int calculMinute(ArboreBinar* arbore)
{
	int nrTotal = 0;
	if (arbore)
	{
		nrTotal += arbore->info.durataUtilizare*arbore->info.nrUtilizari + calculMinute(arbore->stanga) + calculMinute(arbore->dreapta);
	}

	return nrTotal;
}

int calculValoare(ArboreBinar* arbore)
{
	int valoare = 0;

	if (arbore)
	{
		valoare += arbore->info.durataUtilizare*arbore->info.nrUtilizari * 2 - 20 + calculValoare(arbore->stanga) + calculValoare(arbore->dreapta);
	}

	return valoare;
}

int nrNoduri(ArboreBinar* arbore)
{
	int valoare = 0;
	if (arbore)
	{
		valoare += 1 + nrNoduri(arbore->stanga) + nrNoduri(arbore->dreapta);
	}
	return valoare;
}

//int* statii(ArboreBinar* arb)
//{
//	int lungimeVector = nrNoduri(arb);
//	int* vectorStatii = new int[lungimeVector];
//}

int nrStatii(ArboreBinar*arb)
{
	int nrStatii=0;
	return nrStatii;
}

void main()
{
	FILE* f;
	f = fopen("Biciclete.txt", "r+");

	FILE* g;
	g = fopen("Text.txt", "r+");

	ArboreBinar* a = NULL;

	int nrId;
	int durata;
	int id;
	int nr;

	while (!feof(f))
	{
		Bicicleta b;

		char nume[100], pren[100];
		fscanf(f, "%d %d %d %d %s", &nrId, &durata, &id, &nr, &nume);
		strcat(nume, " ");
		fscanf(f, "%s", &pren);
		strcat(nume, pren);

		b.nrIdentificare = nrId;
		b.durataUtilizare = durata;
		b.idStatie = id;
		b.nrUtilizari = nr;
		b.numeUtilizator = new char[strlen(nume) + 1];
		strcpy(b.numeUtilizator, nume);

		a = inserare(a, b);
	}

	printareInordine(a);

	int nrMinute = calculMinute(a);
	cout << "Numarul total de minute: " << nrMinute<<endl;

	int valoareIncasata = calculValoare(a);
	cout << "Valoarea totala incasata: " << valoareIncasata << endl;
}