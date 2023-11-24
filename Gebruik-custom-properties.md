## gebruik van variabelen in mijn css
![image](https://github.com/Daan645/look-and-feel-custom-properties/assets/54812898/e79a3117-719d-480f-934f-23e559011b04)</br>
Ik heb uit mijn livingstyle guide de buttons gepakt. Hetis handig om bij deze buttons custom buttons te gebruiken voor de kleuren. De primaire secundaire en tertaire kleuren worden namelijk zowel op de buttons gebruikt als over de gehele website.

In mijn code is te zien hoe ik een root aanmaak waarin ik zowel de primaire, secundaire als tertiare kleur aanmaak als een variabele.
```
:root {
    /*colors*/
    --text-color-1: #fff;
    --darkwhite: #D9D9D9;
    --text-color-2: #000;
    --tertiar: #7FAEC5;
    --secundair: #384B61;
    --primary: #4ECD5D;
/*text properties*/
    --text-size: 1em; /*fontSize*/
    --text-font: "Calibri", sans-serif; /*FontFamily for text*/


}
```

Vervolgens heb ik de variabelen opgeroepen en gebruikt in alle 3 de buttons hoe ik dit gedaan heb is hieronder te zien in de code:
```
/*Contact knop*/
.secondary {
    background-color:var(--primary);
    color: white;
    font-weight: 900;
    border-radius: 10px;
    border: 0;
    cursor: pointer;
}
.secondary:hover {
    color: var(--text-color-2);
}
/*einde contactknop einde*/

/*Lees verder knop*/
.readmore{
    color: var(--secundair);
    background-color: var(--tertiar);
    border-radius: 50px;
    padding: 10px 30px 10px 30px;
    font-weight: 800;
    border: none;
    text-transform: uppercase;
}
/*einde lees verder knop*/

/*Send knop*/
.send{
    width: 20%;
    background: var(--tertiar);
    color: #ffffff;
    border: none;
    cursor: pointer;
    padding: 10px;
    font-size: 18px;
    border: 1px solid var(--tertiar);
    transition: 0.5s;
}
/*einde send knop*/

/*Every button*/
.readmore, .secondary, .readmore, .send{
    font-family: var(--text-font);
    font-size: var(--text-size);
}

```

## Structuur
Ik heb voor de structuur van mijn CSS alle elementen van boven naar beneden op goede volgorde gezet. Als er bijvoorbeeld een button boven aan de website staat staat deze ook als eerste in de CSS omdat deze van boven naar beneden leest net het zo makkelijker te vinden is. Boven aan heb ik de root gezet omdat deze globaal voor de hele pagina gebruikt wordt. Ook heb ik met comments geplaatst bij welk element een class hoort.