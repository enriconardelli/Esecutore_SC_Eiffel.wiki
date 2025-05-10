# Introduzione

Questa specifica descrive la struttura dei file XML che sono riconosciuti ed eseguiti dal progetto SC_XML_fs_1 scritto in EIFFEL. La specifica si basa sulla specifica SCXML (StateChart XML del W3C https://www.w3.org/TR/2015/REC-scxml-20150901/) con alcune variazioni per renderla più semplice. Il progetto SC_XML_fs_1 dovrebbe rilevare tutti i file XLM che non soddisfano questa specifica.

# Definizioni

Nel seguente testo saranno usate le seguenti definizioni:
- id illegittimo è una stringa che è vuota o blank o 'NULL' o contiene spazi interni. Le altre stringe sono considerate id legittimi. 
- Con *deve* si intende una caratteristica che se non viene soddisfatta dà luogo a un XML non conforme a questa specifica.
- Con *può* o *è possibile* si intende una caratteristica la cui presenza è opzionale

# Specifiche

## &lt;scxml&gt;

Questo deve essere l'elemento di massimo livello del file. 

Deve avere attributo *'xmlns'* con valore 'http://www.w3.org/2005/07/scxml'. 
Deve avere attributo *'version'* con valore '1.0'.
 È possibile inserire attributo *'initial'* per specificare lo stato iniziale. Se c'è *'initial'* il suo valore deve essere un *'id'* valido cioè deve essere *'id'* di uno stato che gli è figlio. (warning se non è presente *'initial'*) 

#### Può avere come figli:
- &lt;state&gt;
- &lt;parallel&gt;
- &lt;final&gt;
- &lt;datamodel&gt;

È obbligatorio che ci sia almeno un figlio *&lt;state&gt;* o  *&lt;parallel&gt;*.

## &lt;datamodel&gt;
È un elemento wrapper che contiene 0 o più elementi *&lt;data&gt;*. (warning se ne contiene 0) 

## &lt;data&gt;
Serve per dichiarare le variabili del Datamodel. Deve avere come attributi *'id'* e *'expr'*.
*'id'* deve essere un id legittimo.
*'expr'* deve essere 'true' o 'false' oppure un intero. Se *'expr'* è un intero la variabile viene considerata intera; Se *'expr'* è 'true' o 'false' la variabile viene considerata booleana

## &lt;final&gt;
Rappresenta uno stato finale. Deve avere attributo *'id'*. *'id'* deve essere un id legittimo.

## &lt;state&gt;
Rappresenta uno stato XOR. Se non ha figli *&lt;state&gt;* o *&lt;parallel&gt;* si chiama stato atomico, altrimenti si chiama stato gerarchico.
Deve avere attributo *'id'*. *'id'* deve essere un id legittimo e non può essere un duplicato.
Può avere *'initial'* come attributo se e solo se non è uno stato atomico. L'eventuale valore di *'initial'* deve essere l' *'id'* di un figlio dello stato. 

Se è figlio di un *&lt;parallel&gt;* può avere l'attributo *'priority'* con valore un intero, per scegliere esplicitamente le priorità delle transizioni che partono dai figli dello stato parallel.

#### Può avere come figli:
- &lt;transition&gt;
- &lt;onentry&gt;
- &lt;onexit&gt;
- &lt;history&gt;
- &lt;state&gt;
- &lt;parallel&gt;

Se ci sono più di un figlio *&lt;history&gt;* , allora vengono ignorati gli elementi *&lt;history&gt;* successivi al primo

## &lt;parallel&gt;
Rappresenta uno stato AND.
Deve avere attributo *'id'*. *'id'* deve essere un id legittimo e non può essere un duplicato.
Deve avere come figlio *&lt;state&gt;* o *&lt;parallel&gt;*

Se è figlio di un *&lt;parallel&gt;* può avere l'attributo *'priority'* con valore un intero, per scegliere esplicitamente le priorità delle transizioni che partono dai figli dello stato parallel.

#### Può avere come figli:
- &lt;transition&gt;
- &lt;onentry&gt;
- &lt;onexit&gt;
- &lt;history&gt;
- &lt;state&gt;
- &lt;parallel&gt;

*&lt;history&gt;* dovrebbe essere unico.
	
## &lt;transition&gt;

Deve avere attributo *'target'* . Il valore di *'target'* deve essere l' *'id'* di uno stato o gli *'id'* di più stati separati da almeno uno spazio.
Se ho più stati target ho una transizione fork.
Se c'è un solo *'id'* come valore di *'target'*, *'transition'* può avere attributo *'source'* per indicare una transizione merge che ha come stati di partenza lo stato in cui questa transizione è presente e l' *'id'* o gli *'id'* specificati in *'source'*. Se *'source'* è vuoto c'è un warning.  Non è possibile avere una transizione fork e merge contemporaneamente. Viene segnalato un errore se le sorgenti o le destinazioni non sono compatibili per le transizioni merge e fork.

La transizione singola è illegale se il minimo antenato comune (MAC)  di sorgente e destinazione è &lt;parallel&gt; ed è diverso da sorgente e destinazione (_attraversamento frontiera_), oppure se MAC è &lt;parallel&gt; e sorgente e destinazione sono uno antenato dell'altro e sono collegati da una sequenza continua di sotto-stati tutti &lt;parallel&gt; dal più alto al genitore del più basso (_verticale di paralleli_). 
Il motivo per cui questi due tipi di transizioni sono illegali è il seguente:
* una transizione che attraversa la frontiera fra componenti parallele è concettualmente scorretta dal momento che queste sono tutte in esecuzione contemporanea e quindi non ha senso dire che lo stato "passa" da una componente all'altra
* una transizione che va in verticale connettendo in modo continuo stati che sono tutti paralleli dal più alto fino al genitore del più basso è concettualmente scorretta dal momento che non viene effettuata una transizione che sceglie uno stato in alternativa ad altri: anche quando il più basso è XOR, se il genitore è AND (e ci sono tutti AND risalendo fino al più alto), andare nello stato più basso vuol dire andare anche in tutti gli stati fratelli del più basso che sono figli dello stesso stato AND.

C'è un esempio con svariate transizioni legali e illegali in [questo documento](https://github.com/enriconardelli/Esecutore_SC_Eiffel/blob/master/SC_XML_fs_1/test_data/transizioni/transizioni-legali-illegali.pdf).


La transizione singola può avere l'attributo *'type'* con valore 'internal' per specificare se la transizione è interna quando è possibile.
*transition* può avere attributo *'event'* con valore qualsiasi.
*transition* può avere attributo *'cond'*. L'eventuale valore di *'cond'* non può essere stringa vuota o blank o NULL. La condizione deve l'id di un booleano nel datamodel oppure l'id di un intero nel datamodel seguito da una espressione seguita da un valore intero.
L'espressione deve essere una tra le seguenti:'>', '<', '<=', '>=', '=', '/='. 

Può avere l'attributo *'priority'* con valore un intero, per scegliere esplicitamente le priorità tra le transizioni figlie di uno stesso stato.

#### Può avere come figli:
- &lt;assign&gt;
- &lt;log&gt;

 *&lt;assign&gt;* e  *&lt;log&gt;* possono occorrere 0 o più volte. Altri elementi vengono ignorati con un warning

## &lt;onentry&gt;

#### Può avere come figli:
- &lt;assign&gt;
- &lt;log&gt;

 *&lt;assign&gt;* e  *&lt;log&gt;* possono occorrere 0 o più volte. Altri elementi vengono ignorati con un warning

## &lt;onexit&gt;

#### Può avere come figli:
- &lt;assign&gt;
- &lt;log&gt;

 *&lt;assign&gt;* e  *&lt;log&gt;* possono occorrere 0 o più volte. Altri elementi vengono ignorati con un warning

## &lt;assign&gt;
*'assign'* deve avere attributo *'location'* e *'expr'*. Il valore di *'location'* deve essere l'*'id'* di un *'data'* nel  *'datamodel'*.   Il valore di *'expr'* deve essere un valore tra questi: 'true' , 'false' , 'inc' , 'dec' o un intero.

## &lt;log&gt;
*'log'* deve avere attributo *'name'*. Il valore di *'name'* può essere qualsiasi. 

## &lt;history&gt;
Attualmente questo elemento può essere figlio solo di *'state'*  (warning se figlio di *'paralle'*).
Può avere attributo *'type'*. Il valore di *'type'* può essere 'deep', negli altri casi viene considerato 'shallow'.
