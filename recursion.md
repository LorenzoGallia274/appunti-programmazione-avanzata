# Scheletro Generale di Ricorsione

```python
import copy

# ⚪ 0 - Metodo di avvio (Wrapper)
def avvia_ricorsione(self, ...):
    # COSA FARE SEMPRE:
    # 1. Resetta le variabili di istanza del risultato (es. self._best_sol = [], self._best_score = 0 o float("inf"))
    # 2. Inizializza la soluzione parziale (vuota [] oppure con l'elemento di partenza)
    # 3. Inizializza eventuali strutture di supporto (es. set di elementi già usati)
    # 4. Lancia self._recursion(parziale, ..., level=0)
    # 5. Restituisci self._best_sol (e/o self._best_score)
    pass


def _recursion(self, parziale, ..., level):
    # 🟤 A - Istruzioni da eseguire SEMPRE a ogni chiamata
    # - Se OGNI stato intermedio è una soluzione valida:
    #     calcola lo score di `parziale`; se batte `self._best_score`,
    #     aggiorna `self._best_score` e salva con `copy.deepcopy(parziale)`.
    # - Pruning (opzionale): se dallo stato attuale è matematicamente impossibile
    #     battere `self._best_score`, fai subito `return`.

    # 🟢 B - Condizione di terminazione (Caso base)
    if terminal_condition:
        # - Verifica se hai raggiunto il limite (es. level == max_level, len(parziale) == N, obiettivo raggiunto).
        # - Se SOLO gli stati finali sono soluzioni valide:
        #     confronta `parziale` con `self._best_score` e salva con `copy.deepcopy(parziale)`.
        return  # OBBLIGATORIO: senza return il codice entra comunque nel for!

    # 🔄 Loop sui candidati disponibili a questo livello
    # - Itera su tutte le scelte possibili nello stato attuale.
    # - Se l'ordine NON conta (sottoinsiemi/combinazioni), itera partendo
    #   dall'indice corrente/successivo per evitare duplicati.
    for candidato in candidati:

        # 🟡 C - Vincoli prima di scendere in ricorsione (Filtro)
        # - Controlla che `candidato` sia ammissibile rispetto a `parziale`
        #   (es. non già presente, rispetta vincoli di soglia/budget/regole del problema).
        # - Se non è valido, salta (puoi anche scrivere: if not valido: continue).
        if filter:

            # 🔵 D - Aggiornamento dello stato parziale
            # - Aggiungi `candidato` a `parziale` (es. parziale.append(candidato)).
            # - Aggiorna eventuali strutture mutabili di supporto (es. set.add(candidato)).
            compute_partial()

            # 🔴 E - Chiamata ricorsiva
            # - Passa `parziale` aggiornato e avanza lo stato (es. level + 1).
            # - Per valori immutabili (int, float), passa direttamente il nuovo valore
            #   come argomento (es. somma + peso) così non dovrai fare backtracking su quelli.
            self._recursion(parziale, ..., level + 1)

            # 🟣 F - Backtracking (Ripristino dello stato)
            # - Annulla ESATTAMENTE tutto ciò che hai modificato in 🔵 D sulle strutture mutabili
            #   (es. parziale.pop(), set.remove(candidato)).
            back_tracking()
```

## Regole d'oro (da controllare sempre)
* **Salvataggio:** usa **sempre** `copy.deepcopy(parziale)` (o `list(parziale)` se contiene solo oggetti immutabili/riferimenti non modificati). Mai scrivere `self._best_sol = parziale`.
* **Dove salvare la soluzione migliore:**
  * Salva in **🟤 A** se puoi fermarti a qualsiasi lunghezza/passo.
  * Salva in **🟢 B** se la soluzione è valida solo quando raggiunge la condizione finale.
* **Simmetria D ↔ F:** ogni operazione che modifica una lista, un set o un dizionario in **🔵 D** deve avere la sua operazione inversa in **🟣 F**.
