<!-- src/lib/components/Button.svelte -->
<script>
  export let texto = "Click aquí";
  export let tipo = "primary"; // primary, secondary
</script>

<button class={tipo}>
  {texto}
</button>

<style>
  button {
    padding: 12px 24px;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
    transition: all 0.3s;
    font-weight: 600;
  }
  
  .primary {
    background: #2563eb;
    color: white;
  }
  
  .primary:hover {
    background: #1d4ed8;
    transform: scale(1.05);
  }
  
  .secondary {
    background: #64748b;
    color: white;
  }
  
  .secondary:hover {
    background: #475569;
    transform: scale(1.05);
  }
</style>