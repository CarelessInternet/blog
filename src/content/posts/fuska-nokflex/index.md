---
title: 'Hur man fuskar NOKflex'
description: 'Snabb guide att få rätt på varje matteuppgift.'
published: 2026-03-07 23:43:00
tags: ['Matematik', 'NOKflex', 'Gymnasiet']
---

Om du hatar att se gul eller till och med röd på dina klarade övningar, denna guide är för dig!

## Instruktioner (på Firefox)

1. Gå till uppgiften du vill hitta lösningen till.

![NOKflex uppgiften.](./uppgift.png 'Bild på själva NOKflex uppgiften.')

2. Öppna "Developer Tools" eller s.k. "Inspect Element" genom att antingen klicka på F12, Ctrl + Shift + I, eller högerklicka och klicka på "Inspect". Sedan klicka på "Network" fliken.

![Network fliken.](./network.png 'Bild på Network fliken i Developer Tools.')

3. Ladda om NOKflex. Du bör se många nya rader på fliken. Hitta den som har `subpart?assignmentId=...` i namn med `GET` som metod. **Kom ihåg nummret som ges av `current_assignment_id`!**

![Subpart info.](./subpart.png 'Bild på Subpart detaljer i Developer Tools.')

4. Öppna `subpart` listen och klicka på `assignments`. Hitta elementet som har den rätta `assignmentId` enligt `current_assignment_id` i instruktionen ovanför. Öppna den, och sedan skrolla ner till `solutions` och öppna den. **Där står lösningen!**

![Assignment listen.](./assignment.png 'Bild på de olika uppgifterna i Developer Tools.')

![Lösningen till övningen.](./lösning.png 'Bild på lösningen till övningen enligt Developer Tools.')

Om det är svårt att förstå vad som står i svaret, kopiera hela svaret och använd koden nedan i t.ex. [JSFiddle](https://jsfiddle.net) för att läsa den på riktigt matematiskt språk. Ändra på `answers` konstanten till det du kopierade.

```html
<div id="answer"></div>
```

```js
const answers = KOPIERA SVARET HÄR;

document.getElementById("answer").innerHTML = answers[0].text;

```

![Lättläst svar](./kod.png 'Bild på ett lättare svar att läsa.')

![Motsvarande lösning](./motsvarande.png 'Bild på motsvarande lösning på NOKflex.')

## Varför fungerar det?

NOKflex är client-side rendered, vilket innebär att allt innehåll laddas på din webbläsare i stället för NOKflex servrarna. De valde att ha alla lösningar till avsnittet i förväg på din webbläsare för någon anledning, därför har vi tillgång till dessa lösningar.
