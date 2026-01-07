<script>
  let a = 0;
  let b = 0;
  let result = 0;

  function tambah() {
    result = Number(a) + Number(b);
  }

  function kurang() {
    result = Number(a) - Number(b);
  }

  function kali() {
    result = Number(a) * Number(b);
  }

  function bagi() {
    result = b != 0 ? Number(a) / Number(b) : "Tidak bisa dibagi 0";
  }
</script>

<h1>Kalkulator Sederhana</h1>

<input type="number" bind:value={a} placeholder="Angka pertama" />
<input type="number" bind:value={b} placeholder="Angka kedua" />

<div class="btn">
  <button on:click={tambah}>+</button>
  <button on:click={kurang}>-</button>
  <button on:click={kali}>×</button>
  <button on:click={bagi}>÷</button>
</div>

<h2>Hasil: {result}</h2>

<style>
  h1 {
    text-align: center;
  }

  input {
    display: block;
    margin: 10px auto;
    padding: 8px;
    width: 200px;
  }

  .btn {
    text-align: center;
  }

  button {
    margin: 5px;
    padding: 8px 15px;
    font-size: 16px;
  }

  h2 {
    text-align: center;
    margin-top: 20px;
  }
</style>
