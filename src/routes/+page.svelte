<script lang="ts">
  import { onMount } from "svelte";

  let canvas: HTMLCanvasElement;
  let ctx: CanvasRenderingContext2D;

  // 描画設定
  const W = 280;  // 10倍スケールで描いてから縮小するとMNISTに寄せやすい
  const H = 280;
  let brush = 18; // 太さ（好みで調整）
  let drawing = false;

  // 結果
  let pred: number | null = null;
  let prob: number | null = null;
  let error = "";

  onMount(() => {
    ctx = canvas.getContext("2d")!;

    // 黒背景 + 白ペン（MNIST: 黒背景に白字に寄せる）
    ctx.fillStyle = "black";
    ctx.fillRect(0, 0, W, H);

    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.strokeStyle = "white";
    ctx.lineWidth = brush;
  });

  function getPos(e: PointerEvent) {
    const rect = canvas.getBoundingClientRect();
    return { x: e.clientX - rect.left, y: e.clientY - rect.top };
  }

  function start(e: PointerEvent) {
    drawing = true;
    const { x, y } = getPos(e);
    ctx.beginPath();
    ctx.moveTo(x, y);
  }

  function move(e: PointerEvent) {
    if (!drawing) return;
    const { x, y } = getPos(e);
    ctx.lineTo(x, y);
    ctx.stroke();
  }

  function end() {
    drawing = false;
  }

  function clear() {
    pred = null; prob = null; error = "";
    ctx.fillStyle = "black";
    ctx.fillRect(0, 0, W, H);
  }

  // 280x280 → 28x28 に縮小してPNGに（推奨）
  async function canvasTo28PngBlob(): Promise<Blob> {
    const small = document.createElement("canvas");
    small.width = 28;
    small.height = 28;
    const sctx = small.getContext("2d")!;

    // 縮小時の補間（MNIST寄せなら "low" が割と良い）
    sctx.imageSmoothingEnabled = true;
    (sctx as any).imageSmoothingQuality = "low";

    sctx.drawImage(canvas, 0, 0, 28, 28);

    return await new Promise((resolve) =>
      small.toBlob((b) => resolve(b!), "image/png")
    );
  }

  // そのまま280x280で送る版（サーバー側でResizeするならこちらでもOK）
  async function canvasToPngBlob(): Promise<Blob> {
    return await new Promise((resolve) =>
      canvas.toBlob((b) => resolve(b!), "image/png")
    );
  }

  async function predict() {
    pred = null; prob = null; error = "";

    // 推奨：28x28へ縮小して送る（転送も軽い）
    const blob = await canvasTo28PngBlob();
    // const blob = await canvasToPngBlob(); // ←サーバ側でResizeするならこっち

    const fd = new FormData();
    fd.append("file", blob, "digit.png");

    const res = await fetch("http://127.0.0.1:8000/predict", {
      method: "POST",
      body: fd
    });

    if (!res.ok) {
      error = await res.text();
      return;
    }

    const data = await res.json();
    pred = data.pred;
    prob = data.prob ?? (data.probs?.[data.pred] ?? null);
  }
</script>

<div style="display:flex; gap:24px; align-items:flex-start; flex-wrap:wrap;">
  <div>
    <canvas
      bind:this={canvas}
      width={W}
      height={H}
      style="border:1px solid #ccc; touch-action:none;"
      on:pointerdown={start}
      on:pointermove={move}
      on:pointerup={end}
      on:pointercancel={end}
      on:pointerleave={end}
    />

    <div style="margin-top:12px; display:flex; gap:8px;">
      <button class="hover:cursor-pointer" on:click={predict}>判定</button>
      <button class="hover:cursor-pointer" on:click={clear}>クリア</button>
    </div>

    <div style="margin-top:12px;">
      <label>太さ: {brush}px</label>
      <input
        type="range"
        min="6"
        max="40"
        bind:value={brush}
        on:input={() => (ctx.lineWidth = brush)}
      />
    </div>
  </div>

  <div>
    {#if error}
      <p style="color:red">{error}</p>
    {/if}

    {#if pred !== null}
      <h2>予測: {pred}</h2>
      {#if prob !== null}
        <p>確率: {(prob * 100).toFixed(2)}%</p>
      {/if}
    {:else}
      <p>左で数字を書いて「判定」</p>
    {/if}
  </div>
</div>
