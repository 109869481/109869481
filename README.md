## ну привет)

       .\     /.
      .  \___/  .
     .  (o   o)  .
  .---._ \   / _.---.
  /  .'  '-.-'  '.  \
 /  /  .-' | '-.  \  \

|  |  /    |    \  |  |
|  | |     |     | |  |
 \  \ \    |    / /  /
    '._\ '.|.' /_.'
      '.   |   .'
        '._|_.'
    </pre>

    <h1>Hello.</h1>

    <p>
      it's over.
    </p>

    <div class="cipher" title="Base64">
      ниже приведены координаты на
      место.
    </div>

    <div >
      52.362330, 30.389206
    </div>

    <footer>
      <p>
        удачи. — 809 <br>
        <a href="https://github.io" target="_blank" rel="noopener noreferrer">
        </a>
      </p>
    </footer>
  </main>

  <script>
    const keyInput = document.getElementById("keyInput");
    const unlockBtn = document.getElementById("unlockBtn");
    const coords = document.getElementById("coords");
    const status = document.getElementById("status");

    function checkKey() {
      const value = keyInput.value.trim();
      if (value === "809" || value === "109869481") {
        coords.classList.add("revealed");
        status.textContent = "Signal confirmed: 52.362330, 30.389206";
      } else {
        status.textContent = "Epiphany not found.";
      }
    }

    unlockBtn.addEventListener("click", checkKey);
    keyInput.addEventListener("keydown", (event) => {
      if (event.key === "Enter") {
        checkKey();
      }
    });

    console.log("809 :: www.109869481.github.io :: 52.362330, 30.389206");
  </script>
</body>
</html>
