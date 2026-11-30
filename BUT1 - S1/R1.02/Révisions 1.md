# Form
Lorsque l'on veut une liste d'item a choisir dans un form, on utilise la structure suivante :
On peut ajouter un selected disabled pour avoir un item par défaut non sélectionnable.

On ajoute toujours un fieldset dans le form avec les élements séparés par des div.

```html
<form method="POST / GET">
    <fieldset id="form-id">
        <div>
            <label for="cars">Choose a car:</label>
            <select name="cars" id="cars">
                <option value="default" selected disabled>
                    Select an item
                </option>
                <option value="volvo">Volvo</option>
                <option value="saab">Saab</option>
                <option value="opel">Opel</option>
                <option value="audi">Audi</option>
            </select>
        </div>

        <div>
            autre truc du form ......
        </div>
    </fieldset>
</form>
```

# Tableau
tr signifie colonne, th signifie le titre de la colonne et td un élément.
```HTML
<table>
    <tr>
        <th>Produit</th>
        <th>Prix</th>
    </tr>
    <tr>
        <td>Clavier</td>
        <td>45 €</td>
    </tr>
</table>
```

# Ajouter une feuille css
```html
<head>
	<link rel="stylesheet" href="../style/style.css"/>
</head>
```

# Sélecteurs spéciaux utiles css
A B Signifie tous les enfants de A qui sont comme B
A > B signifie le premier B qui se trouve dans A
```css
A B {}
A > B
```

# Heuristiques communes

**Visibilité de l'état du système**
-> on en est le processus en cours

**Prévention des erreurs**

**Correspondance avec le monde réel**
-> adapter la langue, la région, l'heure etc avec l'utilisateur

**Cohérence et standards**
-> Appliquer le meme thème / police etc sur toute l'application

**Contrôle et liberté de l'utilisateur**
-> Permettre à l'utilisateur de refaire une action si il s'est trompé / changé d'avis.
