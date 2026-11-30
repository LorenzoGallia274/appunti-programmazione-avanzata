# Flet — Essenziali per l'esame

## 1. Testo e Input
```python
import flet as ft

# Testo semplice
txt = ft.Text("Titolo", size=20, color="blue", weight=ft.FontWeight.BOLD)

# Campo di testo (lettura: txt_in.value)
txt_in = ft.TextField(label="Inserisci valore", width=200)

# Dropdown (lettura: dd.value)
dd = ft.Dropdown(label="Scegli", width=200, on_change=self._controller.handle_dd)

# Popolare il Dropdown
dd.options.clear()
for item in lista:
    dd.options.append(ft.dropdown.Option(key=str(item.id), text=item.nome))
```

## 2. Bottoni
```python
# Bottone standard (Material)
btn = ft.ElevatedButton(
    text="Calcola",
    on_click=self._controller.handle_calcola,
    disabled=False
)

# Bottone stile iOS (Cupertino)
btn_cup = ft.CupertinoButton(
    text="Esegui",
    bgcolor=ft.Colors.BLUE,
    color=ft.Colors.WHITE,
    on_click=self._controller.handle_esegui
)
```

## 3. Layout e Allineamenti
```python
# Riga orizzontale centrata
row = ft.Row(
    controls=[txt_in, dd, btn],
    alignment=ft.MainAxisAlignment.CENTER
)

# Colonna verticale centrata
col = ft.Column(
    controls=[txt, row],
    horizontal_alignment=ft.CrossAxisAlignment.CENTER
)

# Valori utili di MainAxisAlignment:
# ft.MainAxisAlignment.CENTER
# ft.MainAxisAlignment.START
# ft.MainAxisAlignment.SPACE_BETWEEN
# ft.MainAxisAlignment.SPACE_EVENLY
```

## 4. Lista di Output (`ListView`) e Update
```python
# Dichiarazione nella View
txt_result = ft.ListView(expand=1, spacing=10, padding=20, auto_scroll=True)

# Aggiunta alla pagina
page.add(row, txt_result)

# Aggiornamento nel Controller
self._view.txt_result.controls.clear()
self._view.txt_result.controls.append(ft.Text(f"Risultato: {valore}"))
self._view.update_page()  # chiama page.update()
```

## 5. Controlli utili nel Controller
```python
# Validazione input vuoto o numerico
val = self._view.txt_in.value
if not val:
    self._view.create_alert("Inserire un valore!")
    return

try:
    num = int(val)
except ValueError:
    self._view.create_alert("Inserire un numero intero!")
    return

# Abilitare / Disabilitare un controllo
self._view.btn.disabled = False
self._view.update_page()
```
