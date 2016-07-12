
//////ABC/////Arbori binari de cautare
#include<stdio.h>
#include<iostream>

using namespace std;

struct Pensiune {
	
	char* denumire;
	unsigned int cod_pensiune;
	unsigned int numarMargarete;
	float pretCamera;
	unsigned int numarCamere;
	unsigned int numarCamereOcupate;
};

struct ABC {

	Pensiune* info;
	ABC* dreapta;
	ABC* stanga;
};

Pensiune* crearePensiune(char* denum, unsigned int cod, unsigned int numarM, float pret, unsigned int numarC, unsigned int numarCO)
{
	Pensiune* nou = (Pensiune*)malloc(sizeof(Pensiune));
	nou->denumire = (char*)malloc(sizeof(char)*(strlen(denum) + 1));
	strcpy(nou->denumire, denum);
	nou->cod_pensiune = cod;
	nou->numarMargarete = numarM;
	nou->pretCamera = pret;
	nou->numarCamere = numarC;
	nou->numarCamereOcupate = numarCO;
	return nou;
}

ABC* inserareABC(ABC* radacina, Pensiune* info)
{
	if (!radacina)
	{
		ABC* temp = (ABC*)malloc(sizeof(ABC));
		temp->info = info;
		temp->dreapta = NULL;
		temp->stanga = NULL;
	}
	else
	{
		if (radacina->info->cod_pensiune > info->cod_pensiune)
		{
			radacina->stanga = inserareABC(radacina->stanga, info);
		}
		else
		{
			if (radacina->info->cod_pensiune < info->cod_pensiune)
			{
				radacina->dreapta = inserareABC(radacina->dreapta, info);
			}
		}
		return radacina;
	}
}

//parcugere in adancime= afisam radacina, stanga, dreapta-> afisare preOrdine
//parcugere in latime= afisam stanga, radacina, dreapta-> afisare inOrdine
void parcurgereABC(ABC* radacina)
{
	if (radacina)
	{
		printf("%s %u %u %f %u %u\n", radacina->info->denumire, radacina->info->cod_pensiune, radacina->info->numarMargarete, radacina->info->pretCamera, radacina->info->numarCamere, radacina->info->numarCamereOcupate);
		parcurgereABC(radacina->stanga);
		parcurgereABC(radacina->dreapta);
	}
}

//sub 3

void scriereInFisier(ABC* radacina)
{
	FILE* f = fopen("Scriere.txt", "a+");

	if (radacina)
	{
		//parcurgereInOrdine(radacina->dreapta);
		fprintf(f, "%s %u %u %f %u %u\n", radacina->info->denumire, radacina->info->cod_pensiune, radacina->info->numarMargarete, radacina->info->pretCamera, radacina->info->numarCamere, radacina->info->numarCamereOcupate);
		scriereInFisier(radacina->stanga);
		scriereInFisier(radacina->dreapta);
	}
	fclose(f);
}

//sub 4

void gradOcupare(ABC* radacina, unsigned int cod)
{
	float procentOcupare = 0;

	if (radacina)
	{
		if (radacina->info->cod_pensiune == cod)
		{
			procentOcupare = ((float)radacina->info->numarCamereOcupate / (float)radacina->info->numarCamere) * 100;
			printf("procentul este %f\n", procentOcupare);
		}
		
		gradOcupare(radacina->stanga,cod);
		gradOcupare(radacina->dreapta,cod);
	}
}

//sub 5

ABC* stergereNod(ABC* radacina)
{
	if (radacina)
	{
		if (radacina->stanga == NULL && radacina->dreapta == NULL)
		{
			free(radacina->info->denumire);
			free(radacina->info);
			free(radacina);
			return NULL;
		}
		else
		{
			radacina->stanga = stergereNod(radacina->stanga);
			radacina->dreapta = stergereNod(radacina->dreapta);
		}
	}
	return radacina;
}

void main()
{
	FILE* f = fopen("Fisier.txt", "r");

	Pensiune* pensiune = NULL;
	ABC* radacina = NULL;

	char denumire[30];
	unsigned int cod = 0;
	unsigned int numarM = 0;
	float pret = 0;
	unsigned int numarC = 0;
	unsigned int numarCO = 0;

	if (f)
	{
		fscanf(f, "%s", denumire);

			while (!feof(f))
			{
				fscanf(f, "%u", &cod);
				fscanf(f, "%u", &numarM);
				fscanf(f, "%f", &pret);
				fscanf(f, "%u", &numarC);
				fscanf(f, "%u", &numarCO);

				pensiune = crearePensiune(denumire, cod, numarM, pret, numarC, numarCO);
				radacina = inserareABC(radacina, pensiune);

				fscanf(f, "%s", denumire);
			}
			parcurgereABC(radacina);
			scriereInFisier(radacina);

			printf("-----------------------\n");

			gradOcupare(radacina, 11);

			stergereNod(radacina);
			parcurgereABC(radacina);
	}
}
/////ABC///////
#include<stdio.h>
#include<iostream>

using namespace std;

struct Examen{

	char* materie;
	unsigned int codExamen;
	int numarCredite;
	int numarStudenti;
	int* noteStudenti;
};

struct ABC{

	Examen* info;
	ABC* stanga;
	ABC* dreapta;
};

Examen* creareExamen(char* materie,int cod,int numarC,int numarS,int* note)
{
	Examen* nou=(Examen*)malloc(sizeof(Examen));

	nou->materie=(char*)malloc(sizeof(char)*(strlen(materie)+1));
	strcpy(nou->materie,materie);
	nou->codExamen=cod;
	nou->numarCredite=numarC;
	nou->numarStudenti=numarS;

	nou->noteStudenti=(int*)malloc(sizeof(int)*numarS);
	for(int i=0; i < numarS; i++)
	{
		nou->noteStudenti[i]=note[i];
	}
	return nou;
}

void afisareExamen(Examen* examen)
{
	if(examen)
	{
		printf("%s %u %d %d\n",examen->materie,examen->codExamen,examen->numarCredite,examen->numarStudenti);
		for(int i=0; i < examen->numarStudenti; i++)
		{
			printf("%d\n",examen->noteStudenti[i]);
		}
	}
}

ABC* inserareABC(ABC* radacina,Examen* examen)
{
	if(radacina == NULL)
	{
		ABC* temp=(ABC*)malloc(sizeof(ABC));
		temp->info=examen;
		temp->dreapta=NULL;
		temp->stanga=NULL;
	}
	else
	{
		if(radacina->info->codExamen > examen->codExamen)
		{
			radacina->stanga=inserareABC(radacina->stanga,examen);
		}
		else
		{
			if(radacina->info->codExamen < examen->codExamen)
			{
				radacina->dreapta=inserareABC(radacina->dreapta,examen);
			}
		}
		return radacina;
	}
}

void afisarePostOrdine(ABC* radacina)
{
	if(radacina)
	{
		afisarePostOrdine(radacina->stanga);
		afisarePostOrdine(radacina->dreapta);
		afisareExamen(radacina->info);
	}
}

//sub 5

void promovare(unsigned int cod,ABC* radacina)
{
	int count=0;

	float promovabilitate=0;

	if(radacina)
	{
		if(radacina->info->codExamen == cod)
		{
			for(int i=0; i <= radacina->info->numarStudenti;i++)
			{
				if(radacina->info->noteStudenti[i] >= 5)
				{
					count++;
				}
			}
			promovabilitate=((float)count / (float)radacina->info->numarStudenti)*100.0f ;
			printf("Promovabilitatea este %f\n",promovabilitate);
		}
		else
		{
			promovare(cod,radacina->stanga);
			promovare(cod,radacina->dreapta);
		}
	}
}

//sub 6

void afisareNivel(ABC* radacina, int nivelCurent,int nivelCautat)
{
	if(radacina)
	{
		if(nivelCautat > nivelCurent)
		{
			nivelCurent++;
			afisareNivel(radacina->stanga,nivelCurent,nivelCautat);
			afisareNivel(radacina->dreapta,nivelCurent,nivelCautat);
		}
		else
		{
			if(nivelCurent == nivelCautat)
			{
				printf("%u\n",radacina->info->codExamen);
			}
		}
	}
}

void main()
{
	FILE* f=fopen("Fisier.txt","r");

	Examen* examen=NULL;
	ABC* temp=NULL;

	char materie[30];
	unsigned int cod=0;
	int numarC=0;
	int numarS=0;
	int* note;

	int aux=0;

	if(f)
	{
		fscanf(f,"%s",materie);

		while(!feof(f))
		{
			fscanf(f,"%u",&cod);
			fscanf(f,"%d",&numarC);
			fscanf(f,"%d",&numarS);
			note=(int*)malloc(sizeof(int)*numarS);
			for(int i=0; i < numarS;i++)
			{
				fscanf(f,"%d",&aux);
				note[i]=aux;

				
			}
			examen=creareExamen(materie,cod,numarC,numarS,note);
			temp=inserareABC(temp,examen);

			fscanf(f,"%s",materie);
			
		}
		afisarePostOrdine(temp);
		printf("-----------------\n");
		printf("Promovabilitatea este:\n");
		promovare(34,temp);
		printf("Nivelurile sunt:\n");
		afisareNivel(temp,1,3);
	}
}
////////abc///////
#include<iostream>
#include<stdio.h>

using namespace std;

struct Bicicleta
{
	int nrIdent;
	int durata;
	int statie;
	int nrUtilizari;
	char* numeUtilizator;
};
struct ArboreBinar
{
	Bicicleta info;
	ArboreBinar* stanga;
	ArboreBinar* dreapta;
};

Bicicleta creareBicicleta(int nr, int timp, int statie, int nrUtil,char* nume)
{
	Bicicleta nou;
	nou.nrIdent = nr;
	nou.durata = timp;
	nou.statie = statie;
	nou.nrUtilizari = nrUtil;
	nou.numeUtilizator = (char*)malloc(sizeof(char)*strlen(nume) + 1);
	strcpy(nou.numeUtilizator, nume);

	return nou;
}

ArboreBinar* creareArbore(Bicicleta nou, ArboreBinar* stg, ArboreBinar* drp)
{
	ArboreBinar* ABC = (ArboreBinar*)malloc(sizeof(ArboreBinar));

	ABC->info.nrIdent = nou.nrIdent;
	ABC->info.durata = nou.durata;
	ABC->info.statie = nou.statie;
	ABC->info.nrUtilizari = nou.nrUtilizari;
	ABC->info.numeUtilizator = (char*)malloc(sizeof(char)*(strlen(nou.numeUtilizator) + 1));
	strcpy(ABC->info.numeUtilizator, nou.numeUtilizator);

	ABC->stanga = stg;
	ABC->dreapta = drp;

	return ABC;
}

ArboreBinar* inserareABC(ArboreBinar* radacina, Bicicleta bik)
{
	if (radacina)
	{
		if (bik.durata < radacina->info.durata)
		{
			radacina->stanga = inserareABC(radacina->dreapta, bik);
		}
		else
		{
			radacina->dreapta = inserareABC(radacina->dreapta, bik);
		}
		return radacina;
	}
	else
	{
		ArboreBinar* nou = creareArbore(bik, NULL, NULL);
		return nou;
	}
}

void parcurgereInOrdine(ArboreBinar* radacina)
{
	if (radacina)
	{
		parcurgereInOrdine(radacina->stanga);
		printf("%d %d %d %d %s\n", radacina->info.nrIdent, radacina->info.durata, radacina->info.idStatieParcare, radacina->info.nrUtilizari, radacina->info.numeUtilizator);
		parcurgereInOrdine(radacina->dreapta);
	}
}

///////avl
#include<iostream>

using namespace std;

struct imobil{
	unsigned int id;
	char* numeStr;
	unsigned int nrStr;
	int nrAp;
	int* nrLoc;
	float valoarePlata;
};

imobil* creareImobil(unsigned int id, char* numeStr, unsigned int nrStr, int nrAp, int* nrLoc, float valoarePlata)
{
	imobil* i = (imobil*)malloc(sizeof(imobil));
	i->id = id;
	i->numeStr = (char*)malloc(strlen(numeStr) + 1);
	strcpy(i->numeStr, numeStr);
	i->nrStr = nrStr;
	i->nrAp = nrAp;
	i->nrLoc = (int*)malloc(sizeof(int)*nrAp);
	for (int j = 0; j < nrAp; j++)
		i->nrLoc[j] = nrLoc[j];
	i->valoarePlata = valoarePlata;

	return i;
}

void afisareImobil(imobil* im)
{
	printf("Id: %d, NumeStr: %s, NrStr: %d, NrAp: %d", im->id, im->numeStr, im->nrStr, im->nrAp);
	printf(", NrLoc:");
	for (int i = 0; i < im->nrAp; i++)
	{
		printf(" %d ", im->nrLoc[i]);
	}
	printf(", ValoarePlata: %5.2f", im->valoarePlata);
	printf("\n");
}


struct avl{
	imobil* info;
	int ge;
	avl* st;
	avl* dr;
};

avl* creareAvl(imobil* info)
{
	avl* a = (avl*)malloc(sizeof(avl));
	a->info = info;
	a->ge = 0;
	a->dr = a->st = NULL;

	return a;
}


int max(int a, int b)
{
	return (a>b) ? a : b;
}

int inaltime(avl* radacina)
{
	if (radacina)
		return 1 + max(inaltime(radacina->st), inaltime(radacina->dr));
	else
		return 0;
}

void calculGE(avl* radacina)
{
	int hSt = 0; int hDr = 0;
	hSt = inaltime(radacina->st);
	hDr = inaltime(radacina->dr);
	radacina->ge = hDr - hSt;
}

avl* rotireSimplaStanga(avl* pivot)
{
	avl* pivotNou = pivot->dr;
	pivot->dr = pivotNou->st;
	pivotNou->st = pivot;
	calculGE(pivot);
	calculGE(pivotNou);
	pivot = pivotNou;
	return pivot;
}

avl* rotireSimplaDreapta(avl* pivot)
{
	avl* pivotNou = pivot->st;
	pivot->st = pivotNou->dr;
	pivotNou->dr = pivot;
	calculGE(pivot);
	calculGE(pivotNou);
	pivot = pivotNou;
	return pivotNou;
}

avl* rotireDublaStangaDreapta(avl* pivot)
{
	pivot->st = rotireSimplaStanga(pivot->st);
	pivot = rotireSimplaDreapta(pivot);

	return pivot;
}

avl* rotireDublaDreaptaStanga(avl* pivot)
{
	pivot->dr = rotireSimplaDreapta(pivot->dr);
	pivot = rotireSimplaStanga(pivot);

	return pivot;
}

avl* reechilibrare(avl* pivot)
{
	avl* descendent = NULL;
	calculGE(pivot);
	if (pivot->ge == -2)
	{
		descendent = pivot->st;
		if (descendent->ge == -1)
			pivot = rotireSimplaDreapta(pivot);
		else
			pivot = rotireDublaStangaDreapta(pivot);
	}
	if (pivot->ge == 2)
	{
		descendent = pivot->dr;
		if (descendent->ge == 1)
			pivot = rotireSimplaStanga(pivot);
		else
			pivot = rotireDublaDreaptaStanga(pivot);
	}

	return pivot;
}

void inserareAVL(avl*& radacina, avl* nod)
{
	if (radacina == NULL)
		radacina = nod;
	else
	{
		if (nod->info->id < radacina->info->id)
			inserareAVL(radacina->st, nod);
		else
			inserareAVL(radacina->dr, nod);
	}
	radacina = reechilibrare(radacina);
}

void parcurgereSRD(avl* radacina)
{
	if (radacina)
	{
		parcurgereSRD(radacina->st);
		afisareImobil(radacina->info);
		parcurgereSRD(radacina->dr);
	}
}

int j = 0;
void numarImobile(avl* radacina, char* numeStr)
{
	
	if (radacina)
	{
		if (strcmp(radacina->info->numeStr, numeStr) == 0)
			j++;
		numarImobile(radacina->st, numeStr);
		numarImobile(radacina->dr, numeStr);
	}
	
}

int valTotala(avl* radacina)
{
	int totalVal = 0; 
	if (radacina)
	{
		totalVal = totalVal + radacina->info->valoarePlata + valTotala(radacina->st) + valTotala(radacina->dr);
		
	}
	return totalVal;
}

int totalLocatari(avl* radacina)
{
	int totalLoc = 0;
	if (radacina){
		
		for (int i = 0; i < radacina->info->nrAp; i++)
		{
			totalLoc = totalLoc + radacina->info->nrLoc[i];
			totalLocatari(radacina->st);
			totalLocatari(radacina->dr);
		}
		
	}
	return totalLoc;
}

int valPlataPeApt(avl* radacina, unsigned int idCautat)
{
	int loc = 0; int total = 0;
	if (radacina)
	{
		if (radacina->info->id == idCautat)
		{
			for (int i = 0; i < radacina->info->nrAp; i++)
				loc = loc + radacina->info->nrLoc[i];
		}
	//	total = radacina->info->valoarePlata / loc;
		valPlataPeApt(radacina->st,idCautat);
		valPlataPeApt(radacina->dr,idCautat);
	}
	
	return loc;
	
}
void main()
{
	FILE* f = fopen("Text.txt", "r");
	imobil* im = NULL;
	unsigned int id;
	char numeStr[50];
	unsigned int nrStr;
	int nrAp;
	int nrLoc[50];
	float valoarePlata;

	avl* radacina = NULL;
	avl* nod = NULL;

	int valPeIndiv = 0;
	int valPeAp = 0;

	if (!f)
		printf("Eroare la deschidere!");
	else{
		fscanf(f, "%d", &id);
		while (!feof(f))
		{
			fscanf(f, "%c",numeStr);
			fscanf(f, "%[^\t]s",numeStr);
			fscanf(f,"%d%d",&nrStr,&nrAp);
			for (int i = 0; i < nrAp; i++)
			{
				fscanf(f, "%d", &nrLoc[i]);
			}
			fscanf(f, "%f", &valoarePlata);

			im = creareImobil(id, numeStr, nrStr, nrAp, nrLoc, valoarePlata);
			//afisareImobil(im);
			nod = creareAvl(im);
			inserareAVL(radacina, nod);
			fscanf(f, "%d", &id);
		}

		parcurgereSRD(radacina);
		/*numarImobile(radacina, "B-dul Brasov");
		printf("Exista %d imobile pe strada cautata.\n",j);*/
		
		numarImobile(radacina, "B-dul Carol");
		printf("Exista %d imobile pe strada cautata.\n", j);
		int valT = valTotala(radacina);
		printf("Valoare totala:%d\n", valT);
		int nrTIndiv = totalLocatari(radacina);
		printf("Numar total de persoane:%d \n", nrTIndiv);
		valPeIndiv = valT / nrTIndiv;
		printf("Valoarea de plata la intretinere pentru o persoana este: %d\n", valPeIndiv);

		valPeAp = valPlataPeApt(radacina, 12);
		printf("Valoarea de plata pentru apt cautat este: %d", valPeAp);
	}

	fclose(f);
}
//listaDubla///
#include<stdio.h>
#include<iostream>

using namespace std;

struct StudentRestantier {

	char* numeStudent;
	float notaExamen;
};

struct Examen {


	char* codExamen;
	int numarCredite;
	StudentRestantier** listaRestantieri;
	int numarRestantieri;
	float costRestanta;
	
};

struct NodListaDubla {

	Examen* info;
	NodListaDubla* prev;
	NodListaDubla* next;
	
};

struct ListaDublaCirculara {

	NodListaDubla* prim;
	NodListaDubla* ultim;
};

StudentRestantier* creareSarac(char* nume, float nota)
{
	StudentRestantier* nou = (StudentRestantier*)malloc(sizeof(StudentRestantier));
	nou->numeStudent = (char*)malloc(sizeof(char)*(strlen(nume) + 1));
	strcpy(nou->numeStudent, nume);
	nou->notaExamen = nota;
	return nou;
}

Examen* creareExamen(char* cod, int numarCredite,int numarRestantieri, StudentRestantier** student, float cost)
{
	Examen* nou = (Examen*)malloc(sizeof(Examen));
	nou->codExamen = (char*)malloc(sizeof(char)*(strlen(cod) + 1));
	strcpy(nou->codExamen, cod);
	nou->numarCredite = numarCredite;
	nou->numarRestantieri = numarRestantieri;
	nou->listaRestantieri = (StudentRestantier**)malloc(sizeof(StudentRestantier*)*numarRestantieri);
	for (int i = 0; i < numarRestantieri; i++)
	{
		nou->listaRestantieri[i] = (StudentRestantier*)malloc(sizeof(StudentRestantier));
		nou->listaRestantieri[i]->numeStudent = (char*)malloc(sizeof(char)*(strlen(student[i]->numeStudent) + 1));
		strcpy(nou->listaRestantieri[i]->numeStudent, student[i]->numeStudent);
		nou->listaRestantieri[i]->notaExamen = student[i]->notaExamen;
	}
	nou->costRestanta = cost;
	return nou;
}

void afisareExamen(Examen* info)
{
	printf("------------------\n");
	printf("%s %d %d %f\n",info->codExamen,info->numarCredite,info->numarRestantieri,info->costRestanta );
	for (int i = 0; i < info->numarRestantieri; i++)
	{
		printf("%s %.2f\n", info->listaRestantieri[i]->numeStudent, info->listaRestantieri[i]->notaExamen);
	}
	printf("------------------\n");
}

NodListaDubla* creareNod(Examen* info)
{
	NodListaDubla* nod = (NodListaDubla*)malloc(sizeof(NodListaDubla));
	nod->info = info;
	nod->prev = NULL;
	nod->next = NULL;
	return nod;
}

ListaDublaCirculara* inserareLista(ListaDublaCirculara* lista,Examen* info)
{
	if (!lista)
	{
		lista = (ListaDublaCirculara*)malloc(sizeof(ListaDublaCirculara));
		lista->prim = lista->ultim = NULL;
	}
	if (!lista->prim)
	{
		lista->prim = creareNod(info);
		lista->ultim = lista->prim;
		lista->prim->prev = lista->ultim;
		lista->prim->next = lista->ultim;
		
	}
	else
	{
		NodListaDubla* nou = creareNod(info);
		nou->prev = lista->ultim;//am facut legaturile
		nou->next = lista->prim;
		lista->ultim->next = nou;
		lista->prim->prev = nou;// aici am mutat ca nodul inserat sa fie pus ca ultim in lista dubla circulara
		lista->ultim = nou;
		
	}
	return lista;
}

void afisareListaDubla(ListaDublaCirculara* lista)
{
	if (lista)
	{
		printf("Afisare lista dubla\n");
		NodListaDubla* temp = lista->prim;
		if (temp)
		{
			do {
				afisareExamen(temp->info);
				temp = temp->next;
			}
			while (temp != lista->prim);
		}
	}
}

//sub 4

float medie(ListaDublaCirculara* lista,char* cod)
{
	float medie = 0;
	float suma = 0;
	bool gasit = false;
	if (lista)
	{
		if (lista->prim)
		{
			NodListaDubla* temp = lista->prim;

			/*if (lista->prim == lista->ultim)
			{
				if (strcmp(lista->prim->info->codExamen, cod) == 0)
				{
					for (int i = 0; i < lista->prim->info->numarRestantieri; i++)
					{
						suma = suma + lista->prim->info->listaRestantieri[i]->notaExamen;

					}
					medie = suma / lista->prim->info->numarRestantieri;
				}
			}*/
			do
			{
				if (strcmp(temp->info->codExamen, cod) == 0)
				{
					for (int i = 0; i < temp->info->numarRestantieri; i++)
					{
						suma = suma + temp->info->listaRestantieri[i]->notaExamen;
					}
					medie = suma / temp->info->numarRestantieri;
					gasit = true;
				}

				temp = temp->next;
			} while (temp != lista->prim && !gasit);
		}
			
	}
	return medie;
}

// sub 5

void counterCredite(ListaDublaCirculara* lista)
{
	int* vectorFrecvente = (int*)malloc(sizeof(int) * 30);
	for (int i = 0; i < 30; i++)
	{
		vectorFrecvente[i] = 0;
	}

	if (lista)
	{
		if (lista->prim)
		{
			NodListaDubla* temp = lista->prim;

			/*if (lista->prim == lista->ultim)
			{
				printf(" %d credite - %d examene\n", lista->prim->info->numarCredite, 1);
			}
			else
			{*/
				
				do
				{
					vectorFrecvente[temp->info->numarCredite]++;
					temp = temp->next;
				} while (temp != lista->prim);

				for (int i = 0; i < 30; i++)
				{
					if (vectorFrecvente[i] > 0)
					{
						printf(" %d credite - %d examene\n", i, vectorFrecvente[i]);
					}
				}
			//}
		}
	}
}

// sub 6

void stergereListaDubla(ListaDublaCirculara* lista, float pragCostRestanta)
{
	if (lista)
	{
		NodListaDubla* temp = lista->prim;

		if (temp)
		{
			while (temp && temp->info->costRestanta > pragCostRestanta)
			{
				if (temp != lista->ultim)
				{
					lista->prim = lista->prim->next;
					lista->prim->prev = lista->ultim;
					lista->ultim->next = lista->prim;
				}
				else
				{
					lista->prim = lista->ultim = NULL;
				}
				
				printf("Examen sters\n");
				afisareExamen(temp->info);
				free(temp->info->codExamen);
				for (int i = 0; i < temp->info->numarRestantieri; i++)
				{
					free(temp->info->listaRestantieri[i]->numeStudent);
					free(temp->info->listaRestantieri[i]);
				}
				free(temp->info->listaRestantieri);
				free(temp->info);
				free(temp);

				temp = lista->prim;
			}
			
			if (temp)
			{
				do
				{
					if (temp == lista->ultim && temp->info->costRestanta > pragCostRestanta)
					{
						printf("Examen sters\n");
						afisareExamen(lista->ultim->info);
						free(lista->ultim->info->codExamen);
						for (int i = 0; i < lista->ultim->info->numarRestantieri; i++)
						{
							free(lista->ultim->info->listaRestantieri[i]->numeStudent);
							free(lista->ultim->info->listaRestantieri[i]);
						}
						free(lista->ultim->info->listaRestantieri);
						free(lista->ultim->info);
						free(lista->ultim);

						lista->prim = lista->ultim = NULL;
						temp = NULL;
					}
					else
					{
						if (temp->next->info->costRestanta > pragCostRestanta)
						{
							if (temp->next == lista->ultim)
							{
								temp->next = lista->prim;
								lista->prim->prev = temp;
								printf("Examen sters\n");
								afisareExamen(lista->ultim->info);
								free(lista->ultim->info->codExamen);
								for (int i = 0; i < lista->ultim->info->numarRestantieri; i++)
								{
									free(lista->ultim->info->listaRestantieri[i]->numeStudent);
									free(lista->ultim->info->listaRestantieri[i]);
								}
								free(lista->ultim->info->listaRestantieri);
								free(lista->ultim->info);
								free(lista->ultim);

								lista->ultim = temp;
							}
							else
							{
								NodListaDubla* nodSters = temp->next;
								temp->next->next->prev = temp;
								temp->next = temp->next->next;

								printf("Examen sters\n");
								afisareExamen(nodSters->info);
								free(nodSters->info->codExamen);
								for (int i = 0; i < nodSters->info->numarRestantieri; i++)
								{
									free(nodSters->info->listaRestantieri[i]->numeStudent);
									free(nodSters->info->listaRestantieri[i]);
								}
								free(nodSters->info->listaRestantieri);
								free(nodSters->info);
								free(nodSters);
							}
						}
						temp = temp->next;
					}
					
					

				} while (temp && temp != lista->prim);
			}
		}
		
	}
}



void main()
{
	FILE* f = fopen("Fisier.txt", "r");

	char cod[30];
	int numarC = 0;
	StudentRestantier** listaStud;
	int numarRestantieri = 0;
	float costR = 0;

	Examen* examen = NULL;
	ListaDublaCirculara* listaDubla = NULL;

	char auxNume[30];
	float auxNota = 0;


	if (f)
	{
		fscanf(f, "%s", cod);

		while (!feof(f))
		{
			fscanf(f, "%d", &numarC);
			fscanf(f, "%d", &numarRestantieri);
			
			listaStud = (StudentRestantier**)malloc(sizeof(StudentRestantier*)*numarRestantieri);
			for (int i = 0; i < numarRestantieri; i++)
			{
				listaStud[i] = (StudentRestantier*)malloc(sizeof(StudentRestantier));
				fscanf(f, "%s", auxNume);
				listaStud[i]->numeStudent = (char*)malloc(sizeof(char)*(strlen(auxNume) + 1));
				strcpy(listaStud[i]->numeStudent, auxNume);

				fscanf(f, "%f", &auxNota);
				listaStud[i]->notaExamen = auxNota;
			}

			fscanf(f, "%f", &costR);

			examen = creareExamen(cod, numarC, numarRestantieri, listaStud, costR);
			listaDubla = inserareLista(listaDubla, examen);
			fscanf(f, "%s", cod);
		}
		//afisareExamen(examen);
		afisareListaDubla(listaDubla);

		printf("---------------\n\n\n");
		/*float m=medie(listaDubla, "fraier3");
		printf("%f\n", m);

		counterCredite(listaDubla);*/

		stergereListaDubla(listaDubla, 80);
		afisareListaDubla(listaDubla);

		stergereListaDubla(listaDubla, 76);
		afisareListaDubla(listaDubla);

		stergereListaDubla(listaDubla, 75.5);
		afisareListaDubla(listaDubla);

		stergereListaDubla(listaDubla, 72);
		afisareListaDubla(listaDubla);

	}
}
/////////HashTable
#include<stdio.h>
#include<iostream>

using namespace std;

struct Reteta{

	unsigned int numarReteta;
	int numarMedicamente;
	char** listaMedicamente;
	char* numeMedic;
	float valoareBruta;
	int procentCompensare;
};

struct NodStiva{

	Reteta* info;
	NodStiva* next;
};

struct HashChain{

	int dimensiune;
	NodStiva** lista;
};

Reteta* creareReteta(unsigned int numarR,int numarM,char** lista,char* nume,float valoare,int procent)
{
	Reteta* nou=(Reteta*)malloc(sizeof(Reteta));

	nou->numarReteta=numarR;
	nou->numarMedicamente=numarM;
	nou->listaMedicamente=(char**)malloc(sizeof(char*)*numarM);
	for(int i=0; i<numarM;i++)
	{
		nou->listaMedicamente[i]=(char*)malloc(sizeof(char)*(strlen(lista[i])+1));
		strcpy(nou->listaMedicamente[i],lista[i]);
	}
	nou->numeMedic=(char*)malloc(sizeof(char)*(strlen(nume)+1));
	strcpy(nou->numeMedic,nume);
	nou->valoareBruta=valoare;
	nou->procentCompensare=procent;
	
	return nou;
}

void afisareReteta(Reteta* reteta)
{
	if(reteta)
	{
		//printf("NrReteta %u, NrMed %d,Nume %s, Procent %d,  Valoare bruta %f\n",reteta->numarReteta,reteta->numarMedicamente,reteta->numeMedic,reteta->procentCompensare,reteta->valoareBruta);
		printf("%u %d %s %f %d\n",reteta->numarReteta,reteta->numarMedicamente,reteta->numeMedic,reteta->valoareBruta,reteta->procentCompensare);
		for(int i=0; i<reteta->numarMedicamente;i++)
		{
			printf("Lista Medicamente %s\n",reteta->listaMedicamente[i]);
		}
	}

}

NodStiva* inserareNodStiva(NodStiva* stiva,Reteta* info)
{
	if(stiva)
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=stiva;
		return nou;
	}
	else
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=NULL;
		return nou;
	}
}

void afisareStiva(NodStiva* stiva)
{
	NodStiva* temp=stiva;
	while(temp->next)
	{
		afisareReteta(temp->info);
		temp=temp->next;
	}
	afisareReteta(temp->info);
}

HashChain* initializare(int dim)
{
	HashChain* hash=(HashChain*)malloc(sizeof(HashChain));
	hash->dimensiune=dim;
	hash->lista=(NodStiva**)malloc(sizeof(NodStiva*)*dim);

	for(int i=0; i<dim; i++)
	{
		hash->lista[i]=NULL;
	}
	return hash;
}

int functieHash(Reteta* ret,int dim)
{
	int suma=0;
	for(int i=0;i<strlen(ret->numeMedic);i++)
	{
		suma = suma + ret->numeMedic[i];
	}
	return suma%dim;
}

void inserareHash(HashChain* hash,Reteta* info)
{
	int poz=functieHash(info,hash->dimensiune);

	if(!hash->lista[poz])
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=NULL;
		
		hash->lista[poz]=nou;
	}
	else
	{
		hash->lista[poz]=inserareNodStiva(hash->lista[poz],info);
	}
}

void afisareHash(HashChain* hash)
{
	for(int i=0; i < hash->dimensiune; i++)
	{
		if(hash->lista[i])
		{
			printf("Pozitia %d din hash\n\n",i);
			afisareStiva(hash->lista[i]);
		}
		else
		{
			printf("------%d-----\n",i);
		}
	}
}


void valoareNeta(HashChain* hash,Reteta* reteta)
{
	float valNeta=0;

	for(int i=0; i<hash->dimensiune;i++)
	{
		if(hash->lista[i])
		{
			valNeta = hash->lista[i]->info->valoareBruta - hash->lista[i]->info->procentCompensare /100 * hash->lista[i]->info->valoareBruta;
			printf("Pozitia %d\n\n",i);
			printf("Valoarea %f\n\n",valNeta);
			afisareStiva(hash->lista[i]);
		}
	}
}

void main()
{
	FILE* f=fopen("Fisier.txt","r");

	HashChain* hash=initializare(30);

	Reteta* reteta=NULL;
	NodStiva* nod=NULL;

	unsigned int nrReteta=0;
	int nrMed=0;
	char** listaMed=NULL;
	char nume[30];
	float valoare=0;
	int procent=0;

	char aux[70];

	if(f)
	{
		fscanf(f,"%u",&nrReteta);

		while(!feof(f))
		{
			fscanf(f,"%d",&nrMed);

			listaMed=(char**)malloc(sizeof(char*)*nrMed);
			for(int i=0; i<nrMed; i++)
			{
				fscanf(f,"%s",aux);
				listaMed[i]=(char*)malloc(sizeof(char)*(strlen(aux)+1));
				strcpy(listaMed[i],aux);
			}

			fscanf(f,"%s",nume);
			fscanf(f,"%f",&valoare);
			fscanf(f,"%d",&procent);

			reteta=creareReteta(nrReteta,nrMed,listaMed,nume,valoare,procent);
			inserareHash(hash,reteta);

			fscanf(f,"%u",&nrReteta);
		}

		//afisareHash(hash);
		valoareNeta(hash,reteta);
	}

}

///////coada
#include<iostream>
#include<fstream>

using namespace std;

struct Companie
{
	char * idContract;
	char *furnizor;
	float limitaCredit;
	float valCredit;
	int an;
	int luna;
	int zi;
};

struct nod{
	Companie comp;
	nod* next;
};


nod *creareNod(Companie c)
{
	nod*nou= new nod[1];
	nou->comp=c;
	nou->next=NULL;
	return nou; 
}

nod* inserareSfrasitNod(nod* capat, nod* nou) {
	
	if(capat==NULL)
		return nou;
	else {
		nod *p=capat;
		while(p->next!=NULL)
			p=p->next;
			p->next= nou;
			return capat;
	}

}

void afisare(Companie o)
{
	cout<<o.idContract<<" "<<o.furnizor<<" "<<o.limitaCredit<<" "
		<<o.valCredit<<" "<<o.an<<"."<<o.luna<<"."<<o.zi<<endl;

}

void afisareLista(nod *capat) 
{
	if(capat==NULL) 
	{cout<<"Nu exista Companie"<<endl;}
	else {nod*p=capat;		
	while(p!=NULL)	
	{ afisare(p->comp); 
		p=p->next;}
	}
}

void afisareLista2(nod *capat) 
{
	if(capat==NULL) 
		cout<<"Nu exista Companie"<<endl;

	else {
		nod*p=capat;	

			while(p!=NULL)	

				{ 
					if(p->comp.an==2014&&p->comp.luna==5)

					afisare(p->comp); 
					p=p->next;}
				}
}

void ordonareCoada(nod *cap)
{
	if (cap)
	{
		int r = 1;
		while (r)
		{
			r = 0;
			nod *p = cap;
			while (p->next != NULL)
			{
				if (strcmp(p->comp.furnizor,p->next->comp.furnizor) > 0)
				{
					Companie aux = p->comp;
					p->comp =p->next->comp;
					p->next->comp = aux;
					r = 1;
				}
				p = p->next;
			}
		}
	
	}

}

void main()
{
	nod* coada=NULL;

	char buf[100];


	FILE *f;

	if( ! ( f=fopen ("Text.txt", "r") ) )
	cout<<"Fisierul nu a putut fi deschis" ;

	else{
		while(!feof(f))
		{  
			Companie comp;

			fscanf(f, "%s", buf);
			comp.idContract=new char[strlen(buf)+1];
			strcpy(comp.idContract, buf);

			fscanf(f, "%s", buf);
			comp.furnizor=new char[strlen(buf)+1];
			strcpy(comp.furnizor, buf);
			
			fscanf(f,"%f", &comp.limitaCredit);

			fscanf(f,"%f", &comp.valCredit);

			fscanf(f,"%d", &comp.an);
			fscanf(f,"%d", &comp.luna);
			fscanf(f,"%d", &comp.zi);
			

			afisare(comp);

			if(comp.valCredit>20000)
				coada=inserareSfrasitNod(coada, creareNod(comp));
				 
		}
			
		}
		cout << endl << " Lista ordonata alfabetic: " << endl;
	ordonareCoada(coada);
	afisareLista(coada);
	
	fclose(f); 
	cout<<"--------------------------------------"<<endl;
	afisareLista(coada);

	cout<<"--------------------------------------"<<endl;
	afisareLista2(coada);
}
///hashChan
#include<stdio.h>
#include<iostream>

using namespace std;

struct CardTransport{

	unsigned int numarIdentificare;
	char* numeUtilizator;
	float valoareSold;
	char** denumiriStatiiTransport;
	int numarUtilizari;
};


struct NodStiva{

	CardTransport* info;
	NodStiva* next;
};

struct HashChain{

	int dimensiune;
	NodStiva** lista;
};

CardTransport* creareCardTransport(unsigned int numar,char* nume,float valoare,char** denumiri,int numarUtil)
{
	CardTransport* nou=(CardTransport*)malloc(sizeof(CardTransport));
	nou->numarIdentificare=numar;
	nou->numeUtilizator=(char*)malloc(sizeof(char)*strlen(nume)+1);
	strcpy(nou->numeUtilizator,nume);
	nou->valoareSold=valoare;
	nou->denumiriStatiiTransport=(char**)malloc(sizeof(char*)*numar);
	for(int i=0; i<numar;i++)
	{
		nou->denumiriStatiiTransport[i]=(char*)malloc(sizeof(char)*strlen(denumiri[i])+1);
		strcpy(nou->denumiriStatiiTransport[i],denumiri[i]);
	}
	nou->numarUtilizari=numarUtil;
	return nou;
}

void afisareCardTransport(CardTransport* card)
{
	if(card)
	{
		printf("%u %s %f %d\n",card->numarIdentificare,card->numeUtilizator,card->valoareSold,card->numarUtilizari);
		for(int i=0;i<card->numarIdentificare;i++)
		{
			printf("Statiile sunt: %s\n",card->denumiriStatiiTransport[i]);
		}
	}
}



NodStiva* inserareNodStiva(NodStiva* stiva,CardTransport* info)
{
	if(stiva)
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=stiva;
		return nou;
	}
	else
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=NULL;
		return nou;
	}
}

void afisareStiva(NodStiva* stiva)
{
	NodStiva* temp=stiva;
	while(temp->next)
	{
		afisareCardTransport(temp->info);
		
		temp=temp->next;
	}
	afisareCardTransport(temp->info);
	
}

HashChain* initializare(int dim)
{
	HashChain* hash=(HashChain*)malloc(sizeof(HashChain));
	hash->dimensiune=dim;
	hash->lista=(NodStiva**)malloc(sizeof(NodStiva*)*dim);

	for(int i=0; i < dim;i++)
	{
		hash->lista[i]=NULL;
	}
	return hash;
}

int functieHash(CardTransport* card,int dim)
{
	int suma=0;
	for(int i=0;i<strlen(card->numeUtilizator);i++)
	{
		suma=suma + card->numeUtilizator[i];
	}
	return suma%dim;
}

void inserareHash(HashChain* hash,CardTransport* info)
{
	int poz=functieHash(info,hash->dimensiune);

	if(!hash->lista[poz])
	{
		NodStiva* nou=(NodStiva*)malloc(sizeof(NodStiva));
		nou->info=info;
		nou->next=NULL;

		hash->lista[poz]=nou;
	}
	else
	{
		hash->lista[poz]=inserareNodStiva(hash->lista[poz],info);
	}
}

void afisareHash(HashChain* hash)
{
	for(int i=0; i < hash->dimensiune; i++)
	{
		if(hash->lista[i])
		{
			printf("Pozitia %d din hash\n",i);
			afisareStiva(hash->lista[i]);
		}
		else
		{
			printf("-------%d-----\n",i);
		}
	}
}

void numarStatii(HashChain* hash, int id)
{
	NodStiva** vector=hash->lista;
	int nr=0;
	for(int i=0; i < hash->dimensiune; i++)
	{
		if(vector[i])
		{
			NodStiva* lista=vector[i];
			while(lista)
			{
				if(lista->info->numarIdentificare == id)
				{
					nr++;
					printf("Utilizatorul %s trece prin %d statii\n",lista->info->numeUtilizator,nr);
					nr--;
				}
				else
					printf("Utilizatorul %s nu trece pe nicaieri\n",lista->info->numeUtilizator);
				lista=lista->next;
			}
		}
	}
}

void calculSuma(HashChain* hash,int id)
{
	NodStiva** vector=hash->lista;
	float suma=0;
	for(int i=0; i < hash->dimensiune;i++)
	{
		if(vector[i])
		{
			NodStiva* lista=vector[i];
			while(lista)
			{
				if(lista->info->numarIdentificare == id)
				{
					suma = suma + lista->info->numarUtilizari*1.5;
					if(lista->info->valoareSold > suma)
					{
						printf("Suma este %f\n",suma);
					}
					else
					{
						printf("Fraierul circula fara sa ponteze cartela\n");
					}
					
				}
				lista=lista->next;
			}
		}
	}
}

void main()
{
	FILE* f=fopen("Fisier.txt","r");

	HashChain* hash=initializare(30);

	CardTransport* card=NULL;
	NodStiva* nod=NULL;

	unsigned int numarI=0;
	char nume[30];
	float valoare=0;
	int numarUtil=0;
	char** listaStationari;

	char aux[70];

	if(f)
	{
		fscanf(f,"%u",&numarI);

		while(!feof(f))
		{
			fscanf(f,"%s",nume);
			fscanf(f,"%f",&valoare);
			listaStationari=(char**)malloc(sizeof(char*)*numarI);
			for(int i=0; i < numarI;i++)
			{
				fscanf(f,"%s",aux);
				listaStationari[i]=(char*)malloc(sizeof(char)*(strlen(aux)+1));
				strcpy(listaStationari[i],aux);
			}
			fscanf(f,"%d",&numarUtil);

			card=creareCardTransport(numarI,nume,valoare,listaStationari,numarUtil);
			inserareHash(hash,card);

			fscanf(f,"%u",&numarI);
		}
		afisareHash(hash);
		//numarStatii(hash,3);
		calculSuma(hash,3);
	}

	
}
////heap/
#include<stdio.h>
#include<iostream>

using namespace std;

struct ApelUrgenta {

	int idApel;
	char* numeApelant;
	int nivelUrgenta;
	float distantaInterventie;
};

struct Heap {

	int dimMax;
	int dimCoada;
	ApelUrgenta** info;
};

struct NodLista {

	ApelUrgenta* info;
	NodLista* next;
};

struct Coada {

	NodLista* prim;
	NodLista* ultim;
};

ApelUrgenta* creareApelUrgenta(int id, char* nume, int nivel, float distanta)
{
	ApelUrgenta* nou = (ApelUrgenta*)malloc(sizeof(ApelUrgenta));
	nou->idApel = id;
	nou->numeApelant = (char*)malloc(sizeof(char)*(strlen(nume) + 1));
	strcpy(nou->numeApelant, nume);
	nou->nivelUrgenta = nivel;
	nou->distantaInterventie = distanta;
	return nou;

}

void afisareApeluriUrgenta(ApelUrgenta* apel)
{
	printf("%d %s %d %f\n", apel->idApel, apel->numeApelant, apel->nivelUrgenta, apel->distantaInterventie);
}

NodLista* creareNod(ApelUrgenta* apel)
{
	NodLista* nou = (NodLista*)malloc(sizeof(NodLista));
	nou->info = apel;
	nou->next = NULL;
	return nou;
}


Coada* inserareNodLista(Coada* coada, ApelUrgenta* info)
{
	if (coada)
	{
		NodLista* temp;
		temp = creareNod(info);

		if (!coada->prim)//nu am nici un element in coada
		{
			coada->prim = coada->ultim = temp;
		}
		else
		{
			
			coada->ultim->next = temp;
			coada->ultim = temp;
		}

	}
	else
	{
		coada = (Coada*)malloc(sizeof(Coada));
		NodLista* temp;
		temp = creareNod(info);
		coada->prim = coada->ultim = temp;
	}
	return coada;
}

void afisareLista(Coada* cap)
{
	if (cap)
	{
		NodLista* temp = cap->prim;
		while (temp)
		{
			afisareApeluriUrgenta(temp->info);
			temp = temp->next;
		}

	}
}

// initializare heap

Heap* initializare(int dimensiune)
{
	Heap* nou = (Heap*)malloc(sizeof(Heap));
	nou->dimMax = dimensiune;
	nou->info = (ApelUrgenta**)malloc(sizeof(ApelUrgenta*)*dimensiune);
	nou->dimCoada = 0;
	return nou;
}
// redimensionare-> in subiect a scris cu 50% mai mare
Heap* redimensionare(Heap* h)
{
	Heap* nou = (Heap*)malloc(sizeof(Heap));
	nou->dimMax = h->dimMax * 2;
	nou->info = (ApelUrgenta**)malloc(sizeof(ApelUrgenta*)*nou->dimMax);

	for (int i = 0; i < h->dimMax; i++)
		nou->info[i] = h->info[i];
	nou->dimCoada = h->dimCoada;
	delete[] h->info;
	return nou;
}

// functia de aflare a parintelui unui nod->curs Popa
int getParinte(int index)
{
	return (index - 1) / 2;
}

int getCopilStanga(int index)
{
	return index * 2 + 1;
}

int getCopilDreapta(int index)
{
	return (index + 1) * 2;
}

//functia de adaugare in heap

Heap* adaugareHeap(Heap* heap, ApelUrgenta* info)
{
	
	if (heap->dimMax == heap->dimCoada)
		redimensionare(heap);
	heap->info[heap->dimCoada] = info;
	heap->dimCoada++;
	int pozitieCopil = heap->dimCoada - 1;//salvezi in potizia i apelurile introduse
	while (true)
	{
		if (pozitieCopil == 0)
			break;
		else
		{
			int pozitieParinte = getParinte(pozitieCopil);//salvez pozitia parintelui lui j in valoarea i
			if (heap->info[pozitieCopil]->distantaInterventie * heap->info[pozitieCopil]->nivelUrgenta > heap->info[pozitieParinte]->distantaInterventie * heap->info[pozitieParinte]->nivelUrgenta)
			{
				ApelUrgenta* temp = heap->info[pozitieCopil];
				heap->info[pozitieCopil] = heap->info[pozitieParinte];
				heap->info[pozitieParinte] = temp;
				pozitieCopil = pozitieParinte;
			}
			else
			{
				break;
			}
		}
	}
	return heap;

}

void afisareHeap(Heap* heap)
{
	for (int i = 0; i < heap->dimCoada; i++)
	{
		afisareApeluriUrgenta(heap->info[i]);
	}
		
}





Heap* extragereDate(Heap* heap,Coada* &coada)//stergere nod din heap
{
	ApelUrgenta* temp = heap->info[0];
	heap->info[0] = heap->info[heap->dimCoada - 1];
	heap->dimCoada = heap->dimCoada - 1;

	coada = inserareNodLista(coada, temp);
	

	int indexParinte = 0;
	bool interschimbatParinteCuCopil = true;
	while (indexParinte < heap->dimCoada && interschimbatParinteCuCopil)
	{
		int prioritateParinte = heap->info[indexParinte]->nivelUrgenta * heap->info[indexParinte]->distantaInterventie;
		int indexCopilStanga = 2 * indexParinte + 1;
		int indexCopilDreapta = 2 * indexParinte + 2;
		if (indexCopilStanga < heap->dimCoada)
		{
			int prioritateCopilStanga= heap->info[indexCopilStanga]->nivelUrgenta * heap->info[indexCopilStanga]->distantaInterventie;

			if (indexCopilDreapta < heap->dimCoada)
			{
				int prioritateCopilDreapta= heap->info[indexCopilDreapta]->nivelUrgenta * heap->info[indexCopilDreapta]->distantaInterventie;

				int prioritateMaximCopii = prioritateCopilStanga;
				int indexCopilMaxim = indexCopilStanga;
				if (prioritateMaximCopii < prioritateCopilDreapta)
				{
					prioritateMaximCopii = prioritateCopilDreapta;//valoarea din nod->informatia

					indexCopilMaxim = indexCopilDreapta;
					
				}

				if (prioritateParinte < prioritateMaximCopii)
				{
					ApelUrgenta* temp = heap->info[indexParinte];
					heap->info[indexParinte] = heap->info[indexCopilMaxim];
					heap->info[indexCopilMaxim] = temp;

					indexParinte = indexCopilMaxim;
				}
				else {
					interschimbatParinteCuCopil = false;
				}

			}
			else
			{
				//nu am copil dreapta, am doar copil stanga
				if (prioritateParinte < prioritateCopilStanga)
				{
					ApelUrgenta* temp = heap->info[indexParinte];
					heap->info[indexParinte] = heap->info[indexCopilStanga];
					heap->info[indexCopilStanga] = temp;

					indexParinte = indexCopilStanga;
				}
				else
				{
					interschimbatParinteCuCopil = false;
				}
			}
		} else {
		
			interschimbatParinteCuCopil = false;
		}
	}
	
	return heap;
}

//sub 5

float mediePrioritate(Coada* coada)
{
	float medie = 0;
	float prioritate = 0;
	int contor = 0;
	if (coada)
	{
			NodLista* temp = coada->prim;
			while (temp)
			{
				prioritate = prioritate + (float)temp->info->nivelUrgenta * temp->info->distantaInterventie;
				temp = temp->next;
				contor++;
			}
			medie = prioritate / contor;
	}
	return medie;
}

// sub 6

int parcurgereNivel(Heap* heap)
{
	int contor = 0;

	int indexParcurgere = 0;
	int indexCopilStanga = 2 * indexParcurgere + 1;
	while(indexParcurgere < heap->dimCoada && indexCopilStanga < heap->dimCoada)
	{
		indexParcurgere = indexCopilStanga;
	    indexCopilStanga = 2 * indexParcurgere + 1;
	}

	//ies din while cu indexul pozitionat pe ultimul nivel-> primul element din el
	for (int i = indexParcurgere; i < heap->dimCoada; i++)
	{
		if (heap->info[i]->nivelUrgenta == 5)
		{
			contor++;
		}
	}
	
	/*int bla = indexParcurgere;
	while (bla < heap->dimCoada)
	{
		if (heap->info[bla]->nivelUrgenta == 5)
		{
			contor++;
		}
		bla++;
	}*/
	return contor;
}

void main()
{
	FILE* f = fopen("Fisier.txt", "r");

	Heap* heap = initializare(40);
	int id = 0;
	char nume[30];
	int nivel = 0;
	float distanta = 0;

	ApelUrgenta* apel = NULL;

	NodLista* temp = NULL;
	Coada* coada = NULL;

	if (f)
	{
		fscanf(f, "%d", &id);

		while (!feof(f))
		{
			fscanf(f, "%s", nume);
			fscanf(f, "%d", &nivel);
			fscanf(f, "%f", &distanta);

			apel = creareApelUrgenta(id, nume, nivel, distanta);
			heap = adaugareHeap(heap, apel);

			//coada = inserareNodLista(coada, apel);


			fscanf(f, "%d", &id);
		}

	    afisareHeap(heap);

		printf("----------------------\n\n\n");
		NodLista* lista = NULL;

		extragereDate(heap,coada);
		extragereDate(heap,coada);
		extragereDate(heap, coada);
		afisareLista(coada);
		printf("----------------------\n\n\n");
		afisareHeap(heap);

		printf("----------------------\n\n\n");

		float var = 0;
		var=mediePrioritate(coada);
		printf("%f\n", var);

		int contor = 0;

		contor=parcurgereNivel(heap);
		printf("%d\n", contor);
		
	}
}
///////////////////////
#include<conio.h>
#include<fstream>
#include<iostream>


enum TipTest{ TIP1, TIP2, TIP3, default };

struct Test
{
	int codTest;
	TipTest tip;
};

Test* creareTest(int cod, TipTest tip)
{
	Test* test = (Test*)malloc(sizeof(Test));

	test->codTest = cod;
	test->tip = tip;

	return test;
}
void afisareTest(Test* test)
{
	printf("Testul cod %d, tip %d", test->codTest, test->tip);
	printf("\n-----------------------\n");
}

// PROIECT
struct Proiect
{
	unsigned int codProiect;
	char* titluProiect;
	char* beneficiarProiect;
	int nrExecProiect;
	char** lstExecProiect;
	float bugetProiect;

};
Proiect* creareProiect(unsigned int cod, char* titlu, char* beneficiar, int nrexec, char** lstexec, float buget)
{
	Proiect* proiect = (Proiect*)malloc(sizeof(Proiect));

	proiect->codProiect = cod;

	proiect->titluProiect = (char*)malloc(sizeof(char)*(strlen(titlu) + 1));
	strcpy(proiect->titluProiect, titlu);

	proiect->beneficiarProiect = (char*)malloc(sizeof(char)*(strlen(beneficiar) + 1));
	strcpy(proiect->beneficiarProiect, beneficiar);

	proiect->nrExecProiect = nrexec;

	proiect->lstExecProiect = (char**)malloc(sizeof(char*)*nrexec);
	for (int i = 0; i < nrexec; i++)
	{
		proiect->lstExecProiect[i] = (char*)malloc(sizeof(char)*(strlen(lstexec[i]) + 1));
		strcpy(proiect->lstExecProiect[i], lstexec[i]);
	}

	proiect->bugetProiect = buget;

	return proiect;
}
void afisareProiect(Proiect* proiect)
{
	printf("\nProiectul cod: %d \nTitlu: %s \nBeneficiar: %s \nNumar executanti: %d \nBuget: %f \n", proiect->codProiect, proiect->titluProiect, proiect->beneficiarProiect, proiect->nrExecProiect, proiect->bugetProiect);
	for (int i = 0; i < proiect->nrExecProiect; i++)
	{
		printf("Executant: %s \n", proiect->lstExecProiect[i]);
	}
	printf("\n-----------------------\n");
}
// LISTA CIRCULARA

struct NodLista
{
	Proiect* info;
	NodLista* next;
};

NodLista* creareNod(Proiect* proiect)
{
	NodLista* nou = (NodLista*)malloc(sizeof(NodLista));
	nou->info = proiect;
	nou->next = NULL;

	return nou;
}
struct ListaCirculara
{
	NodLista *prim = NULL;
	NodLista *ultim = NULL;
};
void initListaCirculara(ListaCirculara &listaC)
{
	listaC.prim = listaC.ultim = NULL;
}
bool empty(ListaCirculara listaC)
{
	return (listaC.prim == NULL) ? true : false;
}
void inserareListaCirculara(ListaCirculara &listaC, NodLista* nou)
{
	if (empty(listaC))
	{
		listaC.prim = listaC.ultim = nou;
	}
	else
	{
		listaC.ultim->next = nou;
		listaC.ultim = nou;
	}
}

NodLista* getNodLista(ListaCirculara* listaC)
{
	NodLista* tmp = (*listaC).prim;
	(*listaC).prim = tmp->next;
	return tmp;
}

void afisareListaCirculara(ListaCirculara* listaC)
{
	while (!empty(*listaC))
	{
		NodLista* tmp = getNodLista(&*listaC);
		afisareProiect(tmp->info);
	}
}
// STIVA SI COADA

struct NodStiva
{
	Proiect* infoUtil;
	NodStiva* next;
};

struct NodCoada
{
	Proiect* infoUtil;
	NodCoada* next;
};

NodStiva* inserareInceput(NodStiva* stiva, Proiect* proiect)
{
	if (stiva)
	{
		NodStiva* nou = (NodStiva*)malloc(sizeof(NodStiva));
		nou->infoUtil = proiect;
		nou->next = stiva;
		return nou;
	}
	else
	{
		NodStiva* nou = (NodStiva*)malloc(sizeof(NodStiva));
		nou->infoUtil = proiect;
		nou->next = NULL;
		return nou;
	}

}

NodCoada* inserareSfarsit(NodCoada* coada, Proiect* proiect)
{
	if (coada)
	{
		NodCoada* temp = coada;
		while (temp->next)
		{
			temp = temp->next;
		}
		NodCoada* nou = (NodCoada*)malloc(sizeof(NodCoada));
		nou->infoUtil = proiect;
		nou->next = NULL;
		temp->next = nou;
		return coada;
	}
	else
	{
		NodCoada* nou = (NodCoada*)malloc(sizeof(NodCoada));
		nou->infoUtil = proiect;
		nou->next = NULL;
		return nou;
	}
}

NodStiva* extragereInceput(NodStiva* stiva, Proiect*& proiect)
{
	proiect = stiva->infoUtil;
	return stiva->next;
}

NodCoada* extragereInceput(NodCoada* coada, Proiect*& proiect)
{
	proiect = coada->infoUtil;
	return coada->next;
}

void afisareStiva(NodStiva* stiva)
{
	NodStiva* temp = stiva;
	while (temp->next)
	{
		afisareProiect(temp->infoUtil);
		temp = temp->next;
	}
	afisareProiect(temp->infoUtil);
}

void afisareCoada(NodCoada* coada)
{
	NodCoada* temp = coada;
	while (temp->next)
	{
		afisareProiect(temp->infoUtil);
		temp = temp->next;
	}
	afisareProiect(temp->infoUtil);
}



// LISTA DUBLU INLANTUITA (CIRCULARA)

struct NodLD
{
	Proiect* info;
	NodLD* next;
	NodLD* prev;
};

struct LD
{
	NodLD* prim;
	NodLD* ultim;
};

void inserareInceput(LD* lista, Proiect* proiect)
{
	NodLD* nou = (NodLD*)malloc(sizeof(NodLD));
	nou->info = proiect;
	nou->prev = NULL;
	nou->next = lista->prim;

	if (lista->prim == NULL)
	{
		lista->prim = lista->ultim = nou;
	}
	else
	{
		lista->prim->prev = nou;
		lista->prim = nou;
	}
}

void inserareSfarsit(LD* lista, Proiect* proiect)
{
	NodLD* nou = (NodLD*)malloc(sizeof(NodLD));
	nou->info = proiect;
	nou->next = NULL;
	nou->prev = lista->ultim;

	if (lista->ultim == NULL)
	{
		lista->ultim = lista->prim = nou;
	}
	else
	{
		lista->ultim->next = nou;
		lista->ultim = nou;
	}
}

void afisareNormala(LD* lista)
{
	NodLD* temp = lista->prim;

	while (temp->next)
	{
		afisareProiect(temp->info);
		temp = temp->next;
	}
	afisareProiect(temp->info);
}

void afisareInversa(LD* lista)
{
	NodLD* temp = lista->ultim;

	while (temp->prev)
	{
		afisareProiect(temp->info);
		temp = temp->prev;
	}
	afisareProiect(temp->info);
}

Proiect* extragereProiect(LD* lista)
{
	if (lista->prim)
	{
		Proiect* proiect = lista->prim->info;
		NodLD* temp = lista->prim;

		if (lista->prim->next)
		{
			lista->prim = lista->prim->next;
			lista->prim->prev = NULL;
		}
		else
		{
			lista->prim = lista->ultim = NULL;
		}
		//free(temp);
		return proiect;
	}
}



// HASHTABLE LINEAR PROBING

struct HashTableLin
{
	int dim;
	Proiect** proiect;
};

HashTableLin* initializareHashLin(int dim)
{
	HashTableLin* hashlin = (HashTableLin*)malloc(sizeof(HashTableLin));
	hashlin->dim = dim;
	hashlin->proiect = (Proiect**)malloc(sizeof(Proiect*)*dim);

	for (int i = 0; i < dim; i++)
	{
		hashlin->proiect[i] = NULL;
	}

	return hashlin;
}

int functieHashLin(Proiect* proiect, int dim)
{
	int suma = 0;

	for (unsigned int i = 0; i < strlen(proiect->titluProiect); i++)
	{
		suma = suma + proiect->titluProiect[i];
	}

	return suma%dim;
}

void inserareHashLin(HashTableLin* hashlin, Proiect* proiect)
{
	int poz = functieHashLin(proiect, hashlin->dim);
	while (hashlin->proiect[poz])
	{
		poz++;
	}
	hashlin->proiect[poz] = proiect;
}

void afisareHashLin(HashTableLin* hashlin)
{
	for (int i = 0; i < hashlin->dim; i++)
	{
		if (hashlin->proiect[i])
		{
			printf("\nPozitia numarul %d din hashtable linear:\n", i);
			afisareProiect(hashlin->proiect[i]);
		}
		else
		{
			printf("\n---%d---\n", i);
		}
	}
}



// HASHTABLE CHAINING

struct NodStivaHash
{
	Proiect* infoUtil;
	NodStivaHash* next;
};

NodStivaHash* inserareInceputStivaHash(NodStivaHash* stiva, Proiect* proiect)
{
	if (stiva)
	{
		NodStivaHash* nou = (NodStivaHash*)malloc(sizeof(NodStivaHash));
		nou->infoUtil = proiect;
		nou->next = stiva;
		return nou;
	}
	else
	{
		NodStivaHash* nou = (NodStivaHash*)malloc(sizeof(NodStivaHash));
		nou->infoUtil = proiect;
		nou->next = NULL;
		return nou;
	}

}

void afisareStivaHash(NodStivaHash* stiva)
{
	NodStivaHash* temp = stiva;
	while (temp->next)
	{
		afisareProiect(temp->infoUtil);
		temp = temp->next;
	}
	afisareProiect(temp->infoUtil);
}

struct HashTableChain
{
	int dim;
	NodStivaHash** lista;
};

HashTableChain * initializareHashChain(int dim)
{
	HashTableChain* hashchain = (HashTableChain*)malloc(sizeof(HashTableChain));
	hashchain->dim = dim;
	hashchain->lista = (NodStivaHash**)malloc(sizeof(NodStivaHash*)*dim);

	for (int i = 0; i < dim; i++)
	{
		hashchain->lista[i] = NULL;
	}

	return hashchain;
}

int functieHashChain(Proiect* proiect, int dim)
{
	int suma = 0;

	for (unsigned int i = 0; i < strlen(proiect->titluProiect); i++)
	{
		suma = suma + proiect->titluProiect[i];
	}

	return suma%dim;
}

void inserareHashChain(HashTableChain* hashchain, Proiect* proiect)
{
	int poz = functieHashChain(proiect, hashchain->dim);

	if (!hashchain->lista[poz])
	{
		NodStivaHash* nou = (NodStivaHash*)malloc(sizeof(NodStivaHash));
		nou->next = NULL;
		nou->infoUtil = proiect;

		hashchain->lista[poz] = nou;
	}
	else
	{
		hashchain->lista[poz] = inserareInceputStivaHash(hashchain->lista[poz], proiect);
	}
}

void afisareHashChain(HashTableChain* hashchain)
{
	for (int i = 0; i < hashchain->dim; i++)
	{
		if (hashchain->lista[i])
		{
			printf("\nPozitia numarul %d din hashtable chaining:\n", i);
			afisareStivaHash(hashchain->lista[i]);
		}
		else
		{
			printf("\n---%d---\n", i);
		}
	}
}



// ARBORE BINAR DE CAUTARE (ABC)

struct ABC
{
	Proiect* proiect;
	ABC* left;
	ABC* right;
};

ABC* creareABC(ABC* left, ABC* right, Proiect* proiect)
{
	ABC* temp = (ABC*)malloc(sizeof(ABC));

	temp->proiect = proiect;
	temp->left = left;
	temp->right = right;

	return temp;
}

ABC* inserareABC(ABC* arbore, Proiect* proiect)
{
	if (arbore == NULL)
	{
		arbore = creareABC(NULL, NULL, proiect);
		return arbore;
	}
	else
	{
		if ((arbore->proiect->codProiect) > (proiect->codProiect))
		{
			arbore->left = inserareABC(arbore->left, proiect);
		}
		else
		{
			arbore->right = inserareABC(arbore->right, proiect);
		}

		return arbore;
	}
}

void afisareABC_SRD(ABC* arbore)
{
	if (arbore)
	{
		afisareABC_SRD(arbore->left);
		afisareProiect(arbore->proiect);
		afisareABC_SRD(arbore->right);
	}
}

void afisareABC_RSD(ABC* arbore)
{
	if (arbore)
	{
		afisareProiect(arbore->proiect);
		afisareABC_RSD(arbore->left);
		afisareABC_RSD(arbore->right);
	}
}

void afisareABC_SDR(ABC* arbore)
{
	if (arbore)
	{
		afisareABC_SDR(arbore->left);
		afisareABC_SDR(arbore->right);
		afisareProiect(arbore->proiect);
	}
}



// HEAP

struct Heap
{
	int nrElemente;
	int dimMax;
	Proiect** proiect;
};

Heap* initializareHeap(int dimMax)
{
	Heap* heap = (Heap*)malloc(sizeof(Heap));
	heap->dimMax = dimMax;
	heap->proiect = (Proiect**)malloc(sizeof(Proiect*)*dimMax);
	heap->nrElemente = 0;

	for (int i = 0; i < dimMax; i++)
	{
		heap->proiect[i] = NULL;
	}

	return heap;
}

int pozParinte(int i)
{
	return (i - 1) / 2;
}

int pozFiuDreapta(int i)
{
	return (i + 1) * 2;
}

int pozFiuStanga(int i)
{
	return (i * 2 + 1);
}

void inserareHeap(Heap* heap, Proiect* proiect)
{
	heap->proiect[heap->nrElemente] = proiect;
	heap->nrElemente++;

	int j = heap->nrElemente - 1;

	while (true)
	{
		int i = pozParinte(j);

		if (j == 0)
		{
			break;
		}
		else
		if (heap->proiect[i]->codProiect < heap->proiect[j]->codProiect)
		{
			Proiect* p = heap->proiect[j];
			heap->proiect[j] = heap->proiect[i];
			heap->proiect[i] = p;

			j = i;
		}
		else
		{
			break;
		}
	}
}

void afisareHeap(Heap* heap)
{
	for (int i = 0; i < heap->dimMax; i++)
	{
		if (heap->proiect[i])
			afisareProiect(heap->proiect[i]);
	}
}

Proiect* extragereProiect(Heap* heap)
{
	Proiect* proiect = heap->proiect[0];

	heap->proiect[0] = heap->proiect[heap->nrElemente - 1];

	int fiuStanga = pozFiuStanga(0);
	int fiuDreapta = pozFiuDreapta(0);
	int poz = 0;

	while (true)
	{
		if (poz != heap->nrElemente)
		{
			if (heap->proiect[fiuStanga] != NULL && heap->proiect[fiuDreapta] != NULL)
			{
				if (heap->proiect[fiuDreapta]->codProiect > heap->proiect[fiuStanga]->codProiect)
				{
					if (heap->proiect[fiuDreapta]->codProiect > heap->proiect[poz]->codProiect)
					{
						Proiect* temp = heap->proiect[poz];
						heap->proiect[poz] = heap->proiect[fiuDreapta];
						heap->proiect[fiuDreapta] = temp;

						poz = fiuDreapta;
						fiuStanga = pozFiuStanga(fiuDreapta);
						fiuDreapta = pozFiuDreapta(fiuDreapta);
					}
					else break;
				}
				else
				{
					if (heap->proiect[fiuStanga] != NULL)
					{
						if (heap->proiect[fiuStanga]->codProiect > heap->proiect[poz]->codProiect)
						{
							Proiect* temp = heap->proiect[poz];
							heap->proiect[poz] = heap->proiect[fiuStanga];
							heap->proiect[fiuStanga] = temp;

							poz = fiuStanga;
							fiuStanga = pozFiuStanga(fiuStanga);
							fiuDreapta = pozFiuDreapta(fiuStanga);
						}
					}
					else break;
				}
			}
			else break;
		}
		else break;
	}

	return proiect;

}



// AVL

struct AVL
{
	Proiect* proiect;
	int gradEchilibru;
	AVL* stanga;
	AVL* dreapta;
};

int max(int a, int b)
{
	if (a > b)
		return a;
	else
		return b;
}

int inaltimeAVL(AVL* avl)
{
	if (avl)
		return 1 + max(inaltimeAVL(avl->dreapta), inaltimeAVL(avl->stanga));
	else
		return 0;
}

void gradEchilibru(AVL* avl)
{
	if (avl)
		avl->gradEchilibru = inaltimeAVL(avl->dreapta) - inaltimeAVL(avl->stanga);
}

AVL* rotatieSimplaST(AVL* pivot)
{
	AVL* aux = NULL;

	aux = pivot->dreapta;
	pivot->dreapta = aux->stanga;
	aux->stanga = pivot;

	gradEchilibru(pivot);
	gradEchilibru(aux);

	pivot = aux;
	return pivot;
}

AVL* rotatieSimplaDR(AVL* pivot)
{
	AVL* aux = NULL;

	aux = pivot->stanga;
	pivot->stanga = aux->dreapta;
	aux->dreapta = pivot;

	gradEchilibru(pivot);
	gradEchilibru(aux);

	pivot = aux;
	return pivot;
}

AVL* rotatieDublaST(AVL* pivot)
{
	pivot->dreapta = rotatieSimplaDR(pivot->dreapta);
	pivot = rotatieSimplaST(pivot);
	return pivot;
}

AVL* rotatieDublaDR(AVL* pivot)
{
	pivot->stanga = rotatieSimplaST(pivot->stanga);
	pivot = rotatieSimplaDR(pivot);
	return pivot;
}

AVL* reechilibrare(AVL* pivot)
{
	AVL* aux = NULL;
	gradEchilibru(pivot);

	if (pivot->gradEchilibru == 2)
	{
		aux = pivot->dreapta;
		if (aux->gradEchilibru == 1)
		{
			pivot = rotatieSimplaST(pivot);
		}
		else
		{
			pivot = rotatieDublaST(pivot);
		}
	}
	else if (pivot->gradEchilibru == -2)
	{
		aux = pivot->stanga;
		if (aux->gradEchilibru == -1)
		{
			pivot = rotatieSimplaDR(pivot);
		}
		else
		{
			pivot = rotatieDublaDR(pivot);
		}
	}

	return pivot;
}

void inserareAVL(AVL* &avl, Proiect* proiect)
{
	if (avl)
	{
		if (avl->proiect->codProiect < proiect->codProiect)
		{
			inserareAVL(avl->dreapta, proiect);
		}
		else
		{
			if (avl->proiect->codProiect > proiect->codProiect)
			{
				inserareAVL(avl->stanga, proiect);
			}
		}
	}
	else
	{
		AVL* nou = (AVL*)malloc(sizeof(AVL));
		nou->proiect = proiect;
		nou->dreapta = NULL;
		nou->stanga = NULL;
		avl = nou;
	}

	avl = reechilibrare(avl);
}

void afisareAVL_SRD(AVL* avl)
{
	if (avl)
	{
		afisareAVL_SRD(avl->stanga);
		afisareProiect(avl->proiect);
		afisareAVL_SRD(avl->dreapta);
	}
}



//GRAF

struct NodSecundar;

struct NodPrincipal
{
	Proiect* proiect;
	NodPrincipal* next;
	NodSecundar* vecini;
};

struct NodSecundar
{
	//tip coada
	NodPrincipal* principal;
	NodSecundar* next;
};

struct NodStivaV
{
	//stiva de noduri vizitate
	NodPrincipal* principal;
	NodStivaV* next;
};

NodStivaV* inserareStiva(NodStivaV* stiva, NodPrincipal* principal)
{
	NodStivaV* nou = (NodStivaV*)malloc(sizeof(NodStivaV));
	nou->next = stiva;
	nou->principal = principal;

	return nou;
}

NodStivaV* extragereStiva(NodStivaV* stiva, NodPrincipal*& principal)
{
	principal = stiva->principal;
	return stiva->next;
}

NodPrincipal* inserareSfarsitPrincipal(NodPrincipal* principal, Proiect* proiect)
{
	NodPrincipal* nou = (NodPrincipal*)malloc(sizeof(NodPrincipal));
	nou->next = NULL;
	nou->vecini = NULL;
	nou->proiect = proiect;

	if (principal == NULL)
	{
		return nou;
	}
	else
	{
		NodPrincipal* temp = principal;
		while (temp->next)
		{
			temp = temp->next;
		}
		temp->next = nou;
		return principal;
	}
}

NodSecundar* inserareInceput(NodSecundar* secundar, NodPrincipal* principal)
{
	NodSecundar* nou = (NodSecundar*)malloc(sizeof(NodSecundar));
	nou->next = secundar;
	nou->principal = principal;

	return nou;
}

void inserareLegatura(NodPrincipal* principal, Proiect* p1, Proiect* p2)
{
	NodPrincipal* temp = principal;

	while (temp->proiect->codProiect != p1->codProiect)
	{
		temp = temp->next;
	}

	NodPrincipal* deAdaugat = principal;

	while (deAdaugat->proiect->codProiect != p2->codProiect)
	{
		deAdaugat = deAdaugat->next;
	}

	temp->vecini = inserareInceput(temp->vecini, deAdaugat);
}

void afisarePrincipal(NodPrincipal* principal)
{
	NodPrincipal* temp = principal;
	while (temp)
	{
		printf("%d-", temp->proiect->codProiect);
		temp = temp->next;
	}
}

void afisareVecini(NodSecundar* secundar)
{
	NodSecundar* temp = secundar;
	while (temp)
	{
		printf("%d-", temp->principal->proiect->codProiect);
		temp = temp->next;
	}
}

void afisareGraf(NodPrincipal* principal)
{
	NodPrincipal* temp = principal;
	while (temp)
	{
		printf("\nVecinii proiectului cod %d: ", temp->proiect->codProiect);
		afisareVecini(temp->vecini);
		temp = temp->next;
	}
}

bool cautareVizitat(NodStivaV* stiva, NodPrincipal* principal)
{
	NodStivaV* temp = stiva;
	bool status = false;
	while (temp)
	{
		if (temp->principal->proiect->codProiect == principal->proiect->codProiect)
			status = true;
		temp = temp->next;
	}
	return status;
}

NodStivaV* parcurgereDF(NodPrincipal* principal)
{
	NodStivaV* vecini = NULL;
	NodStivaV* drum = NULL;
	NodStivaV* vizitat = NULL;

	vecini = inserareStiva(vecini, principal);
	vizitat = inserareStiva(vizitat, principal);

	while (vecini)
	{
		NodPrincipal* extras = NULL;
		vecini = extragereStiva(vecini, extras);

		while (cautareVizitat(vecini, extras))
			vecini = extragereStiva(vecini, extras);
		drum = inserareStiva(drum, extras);

		NodSecundar* vecin = extras->vecini;
		vizitat = inserareStiva(vizitat, extras);

		while (vecin)

		{
			if (vecin->principal)
			{
				if (!cautareVizitat(vizitat, vecin->principal))
				{
					vecini = inserareStiva(vecini, vecin->principal);
				}
			}
			vecin = vecin->next;
		}
	}
	return drum;
}

void afisareStiva(NodStivaV* stiva)
{
	NodStivaV* temp = stiva;
	while (temp)
	{
		printf("%d-", temp->principal->proiect->codProiect);
		temp = temp->next;
	}
}

void generareMatrice(NodPrincipal* principal)
{
	NodPrincipal* princ = principal;


	while (princ)
	{
		int i = 1;

		while (i <= 7)
		{

			if (princ->vecini)
			{
				if (princ->vecini->principal->proiect->codProiect == i)
				{
					printf("1");
					if (princ->vecini->next)
					{
						princ->vecini = princ->vecini->next;
					}
				}
				else
				{
					printf("0");
				}
			}
			else
				printf("0");
			i++;

		}

		printf("\n");
		princ = princ->next;
	}
}



void main()
{
	Test* test = creareTest(50045, TIP2);
	//afisareTest(test);

	Proiect* p = NULL;
	NodStiva* ns = NULL;
	NodCoada* nc = NULL;
	ListaCirculara lc;
	LD* listaD = (LD*)malloc(sizeof(LD));
	listaD->prim = listaD->ultim = NULL;
	HashTableLin* hashlin = initializareHashLin(25);
	HashTableChain* hashchain = initializareHashChain(27);
	ABC* arboreABC = NULL;
	Heap* heap = initializareHeap(25);
	AVL* arboreAVL = NULL;
	NodPrincipal* principal = NULL;


	FILE* file = fopen("date.txt", "r");

	int cod = 0;
	char titlu[50];
	char beneficiar[50];
	int nrexec = 0;
	char** lstexec;
	float buget = 0;
	char aux[50];

	fscanf(file, "%d", &cod);

	while (!feof(file))
	{
		fscanf(file, "%s", titlu);
		fscanf(file, "%s", beneficiar);
		fscanf(file, "%d", &nrexec);

		lstexec = (char**)malloc(sizeof(char*)*nrexec);
		for (int i = 0; i < nrexec; i++)
		{
			fscanf(file, "%s", aux);
			lstexec[i] = (char*)malloc(strlen(aux) + 1);
			strcpy(lstexec[i], aux);
		}

		fscanf(file, "%f", &buget);

		p = creareProiect(cod, titlu, beneficiar, nrexec, lstexec, buget);
		ns = inserareInceput(ns, p);
		nc = inserareSfarsit(nc, p);

		NodLista* nou = creareNod(p);
		inserareListaCirculara(lc, nou);

		inserareInceput(listaD, p);
		inserareHashLin(hashlin, p);
		inserareHashChain(hashchain, p);
		arboreABC = inserareABC(arboreABC, p);
		inserareHeap(heap, p);
		inserareAVL(arboreAVL, p);

		fscanf(file, "%d", &cod);
	}

	printf("\nSTIVA:\n\n");
	//afisareStiva(ns);
	printf("\n-----------------------\n");

	printf("\nCOADA:\n\n");
	//afisareCoada(nc);
	printf("\n-----------------------\n");

	printf("\nLISTA CIRCULARA:\n\n");
	//afisareListaCirculara(&lc);
	printf("\n-----------------------\n");

	printf("\nLISTA DUBLU-INLANTUITA (afisare normala):\n\n");
	//afisareNormala(listaD);
	printf("\n-----------------------\n");

	printf("\nLISTA DUBLU-INLANTUITA (afisare inversa):\n\n");
	//afisareInversa(listaD);
	printf("\n-----------------------\n");

	Proiect* extrasDinDubla = extragereProiect(listaD);

	printf("\nProiect extras din lista dublu inlantuita:\n");
	//afisareProiect(extrasDinDubla);
	printf("\n-----------------------\n");

	printf("\nLISTA DUBLU-INLANTUITA fara element extras (afisare normala):\n\n");
	//afisareNormala(listaD);
	printf("\n-----------------------\n");

	printf("\nHASH LINEAR:\n\n");
	//afisareHashLin(hashlin);
	printf("\n-----------------------\n");

	printf("\nHASH CHAINING:\n\n");
	//afisareHashChain(hashchain);
	printf("\n-----------------------\n");

	printf("\nABC SRD:\n\n");
	//afisareABC_SRD(arboreABC);
	printf("\n-----------------------\n");

	printf("\nABC RSD:\n\n");
	//afisareABC_RSD(arboreABC);
	printf("\n-----------------------\n");

	printf("\nABC SDR:\n\n");
	//afisareABC_SDR(arboreABC);
	printf("\n-----------------------\n");

	printf("\nHEAP complet:\n\n");
	//afisareHeap(heap);
	printf("\n-----------------------\n");

	Proiect* extras = extragereProiect(heap);

	printf("\nProiect extras din heap:\n");
	//afisareProiect(extras);
	printf("\n-----------------------\n");

	printf("\nHEAP fara element extras:\n\n");
	//afisareHeap(heap);
	printf("\n-----------------------\n");

	printf("\nAVL:\n\n");
	//afisareAVL_SRD(arboreAVL);
	printf("\n-----------------------\n");

	//
	//
	//
	//

	char* Exec1[2] = { "ex11", "ex12" };
	Proiect* p1 = creareProiect(1, "Titlu15", "Beneficiar15", 2, Exec1, 250);

	char* Exec2[3] = { "ex21", "ex22", "ex23" };
	Proiect* p2 = creareProiect(2, "Titlu06", "Beneficiar86", 3, Exec2, 478);

	char* Exec3[1] = { "ex31" };
	Proiect* p3 = creareProiect(3, "Titlu88", "Beneficiar02", 1, Exec3, 315);

	char* Exec4[4] = { "ex41", "ex42", "ex43", "ex44" };
	Proiect* p4 = creareProiect(4, "Titlu13", "Beneficiar55", 4, Exec4, 402);

	char* Exec5[3] = { "ex51", "ex52", "ex53" };
	Proiect* p5 = creareProiect(5, "Titlu87", "Beneficiar14", 3, Exec5, 894);

	char* Exec6[4] = { "ex61", "ex62", "ex63", "ex64" };
	Proiect* p6 = creareProiect(6, "Titlu02", "Beneficiar76", 4, Exec6, 810);

	char* Exec7[2] = { "ex71", "ex72" };
	Proiect* p7 = creareProiect(7, "Titlu39", "Beneficiar41", 2, Exec7, 143);

	principal = inserareSfarsitPrincipal(principal, p1);
	principal = inserareSfarsitPrincipal(principal, p2);
	principal = inserareSfarsitPrincipal(principal, p3);
	principal = inserareSfarsitPrincipal(principal, p4);
	principal = inserareSfarsitPrincipal(principal, p5);
	principal = inserareSfarsitPrincipal(principal, p6);
	principal = inserareSfarsitPrincipal(principal, p7);

	printf("\nCOADA PRINCIPALA GRAF:\n\n");
	afisarePrincipal(principal);
	printf("\n-----------------------\n");

	inserareLegatura(principal, p1, p2);

	inserareLegatura(principal, p2, p6);
	inserareLegatura(principal, p2, p5);

	inserareLegatura(principal, p3, p5);

	inserareLegatura(principal, p4, p6);
	inserareLegatura(principal, p4, p5);


	inserareLegatura(principal, p5, p4);
	inserareLegatura(principal, p5, p3);
	inserareLegatura(principal, p5, p2);

	inserareLegatura(principal, p6, p4);
	inserareLegatura(principal, p6, p2);


	printf("\nGRAF:\n");
	afisareGraf(principal);
	printf("\n-----------------------\n");

	printf("\nMATRICE GRAF:\n\n");
	generareMatrice(principal);
	printf("\n-----------------------\n");

	NodStivaV* stiva = parcurgereDF(principal);

	printf("\nDRUM GRAF:\n\n");
	afisareStiva(stiva);
	printf("\n-----------------------\n");


}
////////heap////
#include<stdio.h>
#include<iostream>

using namespace std;

struct CardAcces{

	int prioritate;
	char* codIdentificare;
	int durataValabilitate;
	float valoareRamasa;
	char* istoricValidari;
};


CardAcces creareCard(int prioritate,char* cod,int durata,float valoare,char* istoric)
{
	CardAcces nou;
	nou.prioritate=prioritate;
	nou.codIdentificare=(char*)malloc(sizeof(char)*strlen(cod)+1);
	strcpy(nou.codIdentificare,cod);
	nou.durataValabilitate=durata;
	nou.valoareRamasa=valoare;
	nou.istoricValidari=(char*)malloc(sizeof(char)*strlen(istoric)+1);
	strcpy(nou.istoricValidari,istoric);
	return nou;
}

void afisareCard(CardAcces* card)
{
	if(card)
	{
		printf("%d %s %d %f %s\n",card->prioritate,card->codIdentificare,card->durataValabilitate,card->valoareRamasa,card->istoricValidari);
	}
}

struct Heap{

	int dimMax;
	int dimCoada;
	CardAcces* card;
};


Heap* initializare(int dim)
{
	Heap* heap=(Heap*)malloc(sizeof(Heap));
	heap->card=(CardAcces*)malloc(sizeof(CardAcces)*dim);
	heap->dimCoada=0;
	heap->dimMax=dim;

	return heap;
}

Heap* redimensionare(Heap* heap)
{
	Heap* nou=(Heap*)malloc(sizeof(Heap));
	heap->card=(CardAcces*)malloc(sizeof(CardAcces)*heap->dimMax*2);

	for(int i=0; i < heap->dimMax; i++)
	{
		nou->card[i]=heap->card[i];
	}
	nou->dimMax=heap->dimMax*2;
	nou->dimCoada=heap->dimCoada;
	delete[] heap->card;

	return nou;

}

int pozParinte(int index)
{
	return (index - 1)/2;
}

int fiuStanga(int i)
{
	return 2*i+1;
}

int fiuDreapta(int i)
{
	return 2*i+2;
}

Heap* inserareHeap(Heap* heap, CardAcces info)
{
	//verificare spatiu disponibil
	if (heap->dimMax == heap->dimCoada)
		heap = redimensionare(heap);
	//inserare card nou
	heap->card[heap->dimCoada] = info;
	heap->dimCoada++;

	//determinam pozitia corecta pt card
	int j = heap->dimCoada - 1;//ajung la pozitia unde am inserat cartea
	while (true)
	{
		if (j == 0)
			break;//e numai cartea introdusa in heap
		int i = pozParinte(j);//calculez pozitia pe care se gaseste parintele cartii introduse
		if (heap->card[j].prioritate > heap->card[i].prioritate)//cardul are prio  mai mare decat parintele
		{
			CardAcces temp = heap->card[j];
			heap->card[j] = heap->card[i];
			heap->card[i] = temp;
			j = i;
		}
		else break;
	}
	return heap;
}

void afisareHeap(Heap* heap)
{
	for(int i=0; i < heap->dimCoada; i++)
	{
		printf("%d %s %d %f %s\n",heap->card[i].prioritate,heap->card[i].codIdentificare,heap->card[i].durataValabilitate,heap->card[i].valoareRamasa,heap->card[i].istoricValidari);
	}
}

//sub 4

void valoareTranzactii(Heap* heap,char* cod)
{
	int suma=0;
	for(int i=0; i < heap->dimCoada; i++)
	{
		if(strcmp(heap->card[i].codIdentificare,cod) == 0)
		{
			suma = suma + heap->card[i].valoareRamasa;
		}
	}
	printf("Suma este: %d\n",suma);
}

// sub 6

void scadenta(Heap* heap, int numarZile)
{
	for(int i=0; i < heap->dimCoada; i++)
	{
		if(heap->card[i].durataValabilitate < numarZile)
		{
			printf("%s %d\n",heap->card[i].codIdentificare,heap->card[i].durataValabilitate);
		}
	}
}

void main()
{
	Heap* heap=initializare(30);
	CardAcces card;

	int prioritate=0;
	char cod[30];
	int durata=0;
	float valoare=0;
	char istoric[30];

	FILE* f=fopen("Fisier.txt","r");

	if(f)
	{
		fscanf(f,"%d",&prioritate);

		while(!feof(f))
		{
			fscanf(f,"%s",cod);
			fscanf(f,"%d",&durata);
			fscanf(f,"%f",&valoare);
			fscanf(f,"%s",istoric);

			card=creareCard(prioritate,cod,durata,valoare,istoric);
			heap=inserareHeap(heap,card);

			fscanf(f,"%d",&prioritate);
		}
		afisareHeap(heap);
		valoareTranzactii(heap,"43");
		scadenta(heap,20);
	}
}
