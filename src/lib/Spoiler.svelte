<script lang="ts">
   const {children} = $props()
</script>

<span tabindex="0" role="button">
   {@render children()}
</span>

<style>
   span {
      background-color: black;

      &:hover, &:focus {
         background-color: unset;
      }
   }
</style>
