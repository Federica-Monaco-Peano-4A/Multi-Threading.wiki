Documentazione MULTI-THREADING 23 Novembre:

MULTI-THREADING / 23.11.19

Esercizio 1:

Si è realizzata una classe Inc1000 in un progetto con classe 
contenente il Main TestInc1000, inizializzando una variabile
Static (COUNT): una variabile STATICA ,anche detta variabile di classe, 
è una variabile condivisa che, all'aumentare di quest' ultima in una classe, 
viene incrementata anche in tutte le altre, in un in un ciclo for, che incrementa
la variabile di 1 per 1000 volte.
Con questo esercizio si vuole dimostrare che il main è un 
Thread a parte, e che quindi anche avviandoli nel main, 
il risultato da 0 perché i 2 threads 
avviati non hanno avuto tempo necessario per elaborare.

RISULTATO :
run:
0
BUILD SUCCESSFUL (total time: 1 second)



Esercizio 2: 

Per accertarsi che i 2 threads (t1, t2) finiscano di elaborare 
il metodo Inc (per incrementare), basta aggiungere nel main, 
il metodo start(), il metodo join().
Questo metodo (join()) mette in attesa i 2 threads,
permettendo loro di elaborare le istruzioni.
Così si ottiene il codice seguente : 

 Inc1000 t1 = new Inc1000();
        Inc1000 t2 = new Inc1000();
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        
        System.out.println(Inc1000.count);


Il risultato del codice è un numero compreso tra 1000 e 2000,
ma che si avvicina molto a 2000, perché il metodo Join() utilizzato mette 
in pausa l'esecuzione del main e attende la fine dell' istruzione critica
(in questo caso attende la fine di t1.start() e di t2.start() ).


run:
1999
BUILD SUCCESSFUL (total time: 1 second)


run:
2000
BUILD SUCCESSFUL (total time: 1 second)


run:
1998
BUILD SUCCESSFUL (total time: 1 second)


Esercizio 3: 

Per evitare di avere conflitti tra i due Threads, bisogna
fare uso della parola chiave Synchronized.
Synchronized quando viene richiamato da un thread , sospende
l' esecuzione degli altri thread presenti finchè il primo thread
( che ha richiamato il metodo Synchronized ) non termina
l' esecuzione, successivamente la fine del primo thread, il metodo Synchronized,
da la possibilità di accedere alla risorsa al thread successivo.
Il risultato riscontrato è il seguente: 


run:
2000
BUILD SUCCESSFUL (total time: 1 second)

