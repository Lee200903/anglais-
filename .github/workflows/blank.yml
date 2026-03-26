<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Flashcards Anglais</title>

<style>
body {
    font-family: Arial;
    background: #111;
    color: white;
    text-align: center;
    padding: 30px;
}

.card {
    background: #1e1e1e;
    border-radius: 20px;
    padding: 40px;
    margin: 20px auto;
    width: 60%;
    font-size: 22px;
    cursor: pointer;
    transition: 0.3s;
}

.card:hover {
    transform: scale(1.02);
}

button {
    padding: 10px 20px;
    margin: 10px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    font-size: 16px;
}

.know { background: #4CAF50; }
.dont { background: #f44336; }

</style>
</head>

<body>

<h1>📚 Flashcards Français → Anglais</h1>
<p>Clique pour voir la réponse</p>

<div class="card" onclick="flipCard()" id="card"></div>

<button class="know" onclick="knowCard()">Je connais 😎</button>
<button class="dont" onclick="dontKnowCard()">Je connais pas 😭</button>

<script>

// CARTES FR → EN
let cards = [
    {q: "Cet endroit est connu pour son château.", a: "This place is known for its castle."},
    {q: "Cet arbre célèbre mesure 65 mètres.", a: "This famous tree is 65 meters tall."},
    {q: "Les silos ont été détruits.", a: "The platform was destroyed."},
    {q: "Qu’en est-il du repas ?", a: "What about the meal?"},
    {q: "Que veux-tu dire ?", a: "What do you mean?"},
    {q: "J’ai besoin de cuisiner.", a: "I need to cook."},
    {q: "Je voudrais une glace.", a: "I would like an ice cream."},
    {q: "J’aimerais visiter Londres.", a: "I would like to visit London."},
    {q: "Les touristes font généralement une visite de Londres.", a: "Tourists usually have a tour of London."},
    {q: "Puis-je vous aider ?", a: "Can I help you?"},
    {q: "Quelle couleur voulez-vous ?", a: "What colour would you like?"},
    {q: "De quelle couleur est le ciel ?", a: "What colour is the sky?"},
    {q: "Quel(le) est-il/elle ?", a: "What’s he/she like?"},
    {q: "Voilà.", a: "Here you are."},
    {q: "Essayez la robe.", a: "Try the dress on."},
    {q: "Ce modèle me va bien.", a: "This style fits me."},
    {q: "Ce pantalon vous va bien.", a: "These trousers are nice."},
    {q: "Combien cela coûte-t-il ?", a: "How much is it?"},
    {q: "Combien coûtent-ils ?", a: "How much are they?"},
    {q: "Ils sont en soldes.", a: "They’re on sale."},
    {q: "Regardons.", a: "Let’s have a look."},
    {q: "Voici 5€ de retour.", a: "Here is €5 change."},
    {q: "De rien / Avec plaisir.", a: "You’re welcome."}
];

// MÉLANGE
cards.sort(() => Math.random() - 0.5);

let current = 0;
let flipped = false;

function showCard() {
    document.getElementById("card").innerText = cards[current].q;
    flipped = false;
}

function flipCard() {
    if (!flipped) {
        document.getElementById("card").innerText = cards[current].a;
        flipped = true;
    }
}

function knowCard() {
    cards.splice(current, 1);

    if (cards.length === 0) {
        document.getElementById("card").innerText = "T’as tout terminé 🧠🔥";
        return;
    }

    current = current % cards.length;
    showCard();
}

function dontKnowCard() {
    current = (current + 1) % cards.length;
    showCard();
}

showCard();

</script>

</body>
</html>

