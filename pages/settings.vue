<script setup lang="ts">
definePageMeta({
  middleware: [
    () => {
      const user = useSupabaseUser()
      if (!user.value) return navigateTo('/login')
    }
  ]
})

const client = useSupabaseClient()
const user = useSupabaseUser()
const toast = useToast()

const state = reactive({
  password: '',
  confirmPassword: ''
})

const loading = ref(false)

const handlePasswordChange = async () => {
  if (!state.password || !state.confirmPassword) {
    toast.add({
      title: 'Uzupełnij pola',
      description: 'Wpisz nowe hasło i powtórz je.',
      color: 'warning'
    })
    return
  }

  if (state.password !== state.confirmPassword) {
    toast.add({
      title: 'Hasła nie są takie same',
      description: 'Sprawdź, czy oba wpisane hasła są identyczne.',
      color: 'warning'
    })
    return
  }

  loading.value = true
  try {
    const { error } = await client.auth.updateUser({ password: state.password })
    if (error) throw error

    state.password = ''
    state.confirmPassword = ''
    toast.add({
      title: 'Hasło zmienione',
      description: 'Nowe hasło zostało zapisane.',
      color: 'success'
    })
  } catch (error: unknown) {
    toast.add({
      title: 'Nie udało się zmienić hasła',
      description: error instanceof Error ? error.message : 'Spróbuj ponownie.',
      color: 'error'
    })
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="flex min-h-[calc(100vh-12rem)] items-center justify-center px-4 py-12">
    <UCard class="w-full max-w-md border border-neutral-200 shadow-xl dark:border-neutral-800">
      <template #header>
        <div class="space-y-1 text-center">
          <div class="mb-2 inline-flex rounded-full bg-primary-50 p-3 text-primary dark:bg-primary-950/50">
            <UIcon name="i-lucide-key-round" class="size-6" />
          </div>
          <h2 class="text-2xl font-bold text-neutral-900 dark:text-white">Zmiana hasła</h2>
          <p class="text-sm text-neutral-500 dark:text-neutral-400">
            {{ user?.email }}
          </p>
        </div>
      </template>

      <UForm :state="state" class="space-y-4" @submit="handlePasswordChange">
        <UFormField label="Nowe hasło" name="password" required>
          <UInput
            v-model="state.password"
            type="password"
            placeholder="••••••••"
            icon="i-lucide-lock"
            size="lg"
            class="w-full"
            autocomplete="new-password"
          />
        </UFormField>

        <UFormField label="Powtórz nowe hasło" name="confirmPassword" required>
          <UInput
            v-model="state.confirmPassword"
            type="password"
            placeholder="••••••••"
            icon="i-lucide-lock"
            size="lg"
            class="w-full"
            autocomplete="new-password"
          />
        </UFormField>

        <div class="pt-2">
          <UButton
            type="submit"
            color="primary"
            size="lg"
            block
            :loading="loading"
            label="Zapisz nowe hasło"
            icon="i-lucide-check"
          />
        </div>
      </UForm>

      <template #footer>
        <div class="text-center">
          <UButton
            to="/calendar"
            variant="link"
            color="neutral"
            size="sm"
            icon="i-lucide-arrow-left"
            label="Wróć do kalendarza"
          />
        </div>
      </template>
    </UCard>
  </div>
</template>