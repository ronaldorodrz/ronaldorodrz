<h1>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/cover-mobile.jpg">
    <img src="./assets/cover.jpg" width="100%" alt="Ronaldo Rodrigues — software engineering and IT support. An ESP32 development board is pictured beside my name.">
  </picture>
</h1>

Hi, I’m **Ronaldo Rodrigues Pedreira**. I study Software Engineering and work as an IT support intern at **Centro Universitário Nobre (UNIFAN)** in Feira de Santana, Bahia, Brazil. On campus, I troubleshoot computers and help people get back to work. Outside the help desk, you’ll often find me writing Python or wiring a sensor to an ESP32.

**[Connect on LinkedIn](https://www.linkedin.com/in/ronaldorodrigueswork/)**  ·  **[Browse my repositories](https://github.com/ronaldorodrz?tab=repositories)**

## Selected projects

### ERP de Varejo

My teammates and I built a terminal inventory system for our data structures course at UNIFAN. It records stock movements, lets the operator undo the last one, and puts low-stock products in a restocking queue. We kept two implementations so we could measure how a change in data structure affected the same task.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/stock-lookup.png">
  <img src="./assets/stock-lookup.gif" width="100%" alt="A search for product 70 visits 10, 20, 30, 40, 50, 60 and 70 in the list. In the AVL tree it visits 40, 60 and 70.">
</picture>

For product **70** in this seven-item example, the list visits **seven products**. The AVL tree reaches it in **three visits** (**40 → 60 → 70**). We also compared Selection Sort and Merge Sort on stock reports with up to 10,000 products.

[Explore the Python project](https://github.com/ronaldorodrz/ERP-Varejo) · [Open the benchmark scripts](https://github.com/ronaldorodrz/ERP-Varejo/tree/main/Testes)

### Deep Sea

How far would you dive for one more piece of treasure if everyone shared the same oxygen tank? I wrote **Deep Sea** during my Python course at the State University of Feira de Santana (UEFS). It began as a turn-based terminal game. In the Pygame version, players choose their moves on a grid, collect treasure and try to make it back to the submarine.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/deep-sea.jpg">
  <img src="./assets/deep-sea.gif" width="100%" alt="Animated cover using the game's own artwork. A red diver swims beneath a submarine in dark teal water.">
</picture>

[Explore Deep Sea](https://github.com/ronaldorodrz/deep-sea) · [Read the terminal version](https://github.com/ronaldorodrz/deep-sea/blob/main/DeepSea.py) · [Read the Pygame version](https://github.com/ronaldorodrz/deep-sea/blob/main/DeepSea2.py)

### Ambiente em Foco

For this university prototype, my teammates and I connected an **ESP32** to a DHT11 temperature and humidity sensor, a combustible-gas sensor and a small OLED display. You can read the measurements right at the board. Over Wi-Fi, the ESP32 sends them to **Firebase Realtime Database**, and our **JavaScript** dashboard updates when a reading changes.

<details>
<summary>Take a closer look at the temperature and humidity sensor</summary>

<p><img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/5/51/Dht11.jpg/500px-Dht11.jpg" width="230" alt="Reference photograph of a blue DHT11 temperature and humidity sensor on its module."></p>

The DHT11 supplies the temperature and relative humidity readings. The gas reading comes from a separate sensor on the prototype. [Reference photo by Edwiyanto](https://commons.wikimedia.org/wiki/File:Dht11.jpg) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

</details>

## What I’m learning

| Area | What I’m working on |
| --- | --- |
| Java | Practicing loops, arrays and matrices. One exercise walks through the same matrix with indexed loops and a for-each loop. [Read the exercise](https://github.com/ronaldorodrz/java-studies/blob/main/Java/Arrays/MultidimensionalArrays.java) |
| Campus IT | Learning how FOG Project captures and deploys disk images and how Veyon helps instructors work with classroom computers. |
| Git & GitHub | I still keep the first repository I created in Gustavo Guanabara’s course. [Open my first repository](https://github.com/ronaldorodrz/curso-git-github) |

<details>
<summary>Artwork credits</summary>

The cover layouts incorporate [Espressif’s ESP32-DevKitC board photograph](https://github.com/espressif/esp-dev-kits/blob/master/docs/_static/esp32-devkitc/esp32-devkitc-board.png). The photograph was resized and placed beside new typography. Both cover layouts are available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The underwater animation uses [artwork from the Deep Sea repository](https://github.com/ronaldorodrz/deep-sea/tree/main/imagens). The search animation follows the product codes visited by the [two ERP implementations](https://github.com/ronaldorodrz/ERP-Varejo).

</details>
