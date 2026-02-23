<script lang="ts">
  import { invalidate } from "$app/navigation"
  import { onMount } from "svelte"
  import type { AuthChangeEvent, Session } from "@supabase/supabase-js"

  let { data, children } = $props()
  const supabase = $derived(data.supabase)
  const session = $derived(data.session)

  onMount(() => {
    const { data } = supabase.auth.onAuthStateChange(
      (event: AuthChangeEvent, _session: Session | null) => {
        if (_session?.expires_at !== session?.expires_at) {
          invalidate("supabase:auth")
        }
      },
    )

    return () => data.subscription.unsubscribe()
  })
</script>

{@render children?.()}
