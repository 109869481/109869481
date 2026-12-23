## ну привет)

input {
      background: #0b0b0a;
      border: 1px solid #2c2c28;
      color: #e6e2d3;
      font-family: inherit;
      font-size: 13px;
      padding: 8px 12px;
      width: 220px;
      outline: none;
    }

    input:focus {
      border-color: #77776f;
    }

    button {
      background: #141412;
      border: 1px solid #2c2c28;
      color: #d8d8d2;
      font-family: inherit;
      font-size: 13px;
      padding: 8px 14px;
      cursor: pointer;
    }

    button:hover {
      border-color: #77776f;
    }

    .status {
      font-size: 12px;
      min-height: 20px;
      margin-top: 10px;
      color: #8b8b82;
    }

    footer {
      margin-top: 38px;
      font-size: 12px;
      color: #66665f;
    }

    a {
      color: #9f9b8e;
      text-decoration: none;
      border-bottom: 1px dotted #4a4a44;
    }

    a:hover {
      color: #ffffff;
      border-bottom-color: #ffffff;
    }
  </style>
</head>
<body>
  <!--
    3301
    ORIGIN: www.109869481.github.io
    LOC: 52.362330, 30.389206
    INSTAR EMERGENCE
  -->
  <main class="container">
    <pre class="cicada" aria-hidden="true">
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
      NTIuMzYyMzMwLCAzMC4zODkyMDY=
    </div>

    <div >
      52.362330, 30.389206
    </div>

    <div class="prompt">
      <input id="keyInput" type="text" placeholder="Enter key (e.g. 3301)" autocomplete="off">
      <button id="unlockBtn" type="button">Verify</button>
    </div>
    <div id="status" class="status"></div>

    <footer>
      <p>
        Good luck. — 809 <br>
        <a href="https://github.io" target="_blank" rel="noopener noreferrer">
          www.109869481.github.io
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
