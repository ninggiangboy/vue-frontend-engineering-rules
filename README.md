# Frontend Engineering Rules
**Stack:** Vue 3 · TypeScript · VueUse · Pinia · TanStack Query · VeeValidate · Zod · Headless UI (Vue)
**Version:** 3.3
**Target:** AI agents + human engineers

---

## HOW TO READ THIS DOCUMENT

Each rule follows this format:
- **RULE ID** — unique identifier for referencing
- **Intent** — why this rule exists
- **Required / Forbidden** — explicit DO / DON'T
- **Code example** — canonical pattern to follow
- **Violation example** — what to never produce

Rules marked `[CRITICAL]` are hard constraints. Violations must be flagged and corrected before output is accepted.

---

# PART 0 — PHILOSOPHY

These principles apply to all code in this project. They inform every rule that follows.

---

### PHIL-01 · Write Simple Code

**Reduce cognitive load above all else.** Every line of code should be immediately understandable to any developer on the team.

- Avoid clever solutions — if you need to explain your code, it is probably too complex
- Favour explicit over implicit — magic is great in fantasy novels, terrible in codebases
- Prefer obvious over elegant — code that reads like plain English is better than code that is "clever"

```ts
// ❌ Clever — high cognitive load
const isEven = (n: number) => !(n & 1)

// ✅ Obvious — zero cognitive load
function isEven(n: number): boolean {
  return n % 2 === 0
}
```

```ts
// ❌ Complex condition — reader must hold 4 things in memory simultaneously
if (val > someConstant && (condition2 || condition3) && (condition4 && !condition5)) { ... }

// ✅ Named variables — each step is readable independently
const isValid = val > someConstant
const isAllowed = condition2 || condition3
const isSecure = condition4 && !condition5
if (isValid && isAllowed && isSecure) { ... }
```

---

### PHIL-02 · Avoid Hasty Abstractions (AHA Programming)

> Prefer duplication over the wrong abstraction.

Code duplication is often **preferable** to premature abstraction.

- Duplication is obvious — you can see exactly what is happening
- Wrong abstractions are expensive — they create complexity that is hard to unwind
- Patterns emerge naturally — after writing similar code 2–3 times, the right abstraction becomes clear
- Change is easier — modifying duplicated code is straightforward; modifying wrong abstractions requires understanding the entire system

**When to abstract:**
- ✅ After 2–3 instances of similar code
- ✅ When the pattern is stable and unlikely to change
- ✅ When the abstraction is obvious to the entire team
- ❌ Before you understand the full scope of use cases
- ❌ To satisfy DRY dogma without clear benefits

---

### PHIL-03 · Prefer URL State Over Pinia for UI State

Global state (Pinia) creates invisible dependencies. For state that comes from user interactions, prefer URL query params via `vue-router`.

```ts
// ❌ Global store for UI state — invisible, not shareable
const { searchQuery } = useSearchStore()
const { currentPage } = usePaginationStore()

// ✅ URL state — shareable, debuggable, bookmarkable
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const searchQuery = computed(() => route.query.q as string ?? '')
const page = computed(() => Number(route.query.page) ?? 1)

function setSearch(q: string) {
  router.push({ query: { ...route.query, q } })
}
```

**Benefits of URL state:**
- Shareable — users can bookmark and share specific states
- Debuggable — app state is visible in the browser URL
- Testable — test different states by changing URLs
- Predictable — state changes are visible and trackable

**When Pinia is appropriate:**
- UI-only state that should NOT be in the URL (modals open/closed, dropdowns)
- Theme preferences (dark/light mode)
- Layout configuration (sidebar collapsed, panel sizes)
- Auth tokens and user session data

---

### PHIL-04 · Obsess Over User Experience

That 2px difference you think nobody will notice? Users feel it.

**Perfect pixel UI:**
- Match designs exactly — use dev tools to measure spacing, font sizes, line heights, radii
- Cross-browser and device testing — verify on Safari, Chrome, Firefox, and real mobile hardware
- Interactive polish — implement hover states, focus rings, pressed/disabled styles, micro-interactions

**Always provide feedback:**
- Loading: prefer skeleton screens over spinners for initial loads
- Mutations: always show a loading indicator during create / update / delete
- Errors: say what happened and how to fix it — avoid jargon
- Success: confirm actions with toasts without interrupting flow

**Prevent layout shift:**
- Always set explicit dimensions for images and videos
- Match skeleton dimensions to final content to avoid jumps
- Animate with `transform`/`opacity` only — never animate layout-affecting properties (`width`, `height`, `top`)

---

# PART 1 — ARCHITECTURE

---

### RULE-ARCH-01 · Layered Architecture [CRITICAL]

**Intent:** Enforce unidirectional data flow and clear separation of concerns.

**Required flow:**
```
Component → Composable → Service → Backend
```

**Layer responsibilities:**

| Layer       | Responsibility                      | Forbidden                        |
|-------------|--------------------------------------|----------------------------------|
| Component   | Render UI, handle user events        | Business logic, API calls        |
| Composable  | Encapsulate reusable reactive logic  | DOM manipulation, direct API calls |
| Service     | HTTP communication                  | Reactive state, Vue imports      |
| Store       | Shared cross-component state        | UI logic, DOM access, API calls  |
| Types       | Data contracts (interfaces/types)   | Logic of any kind                |

---

### RULE-ARCH-02 · File Structure

**Required structure:**
```
/src
  /features
    /user
      UserProfile.vue       <- component (UI only)
      UserList.vue          <- component (UI only)
      useUser.ts            <- composable (stateful logic)
      userService.ts        <- API service (HTTP only)
      userApi.ts            <- TanStack Query API module
      user.types.ts         <- types/interfaces
      user.consts.ts        <- feature-specific constants
  /shared
    /components
      /common              <- design-system components (AppButton, AppInput, ...)
      /composed            <- feature-agnostic composites built from common components
    /composables            <- composables used by 3+ features
    /utils                  <- pure functions, no Vue reactivity
    /consts                 <- global constants (enums, status codes, magic numbers)
    /lib
      apiClient.ts          <- fetch wrapper + interceptors
      api.ts                <- registers all API modules
      queryClient.ts        <- TanStack QueryClient configuration
  /stores                   <- Pinia stores (shared global state only)
  /router
```

**Dependency rules:**
- `features/` may depend on `shared/` — never the reverse
- Features must NEVER depend on other features
- If a composable or component is used by multiple features, move it to `shared/`
- `shared/` has no internal dependencies
- Feature components must consume UI through `shared/components/common` first

**Placement decision test:**
- Used by 1 feature → stays inside that feature folder
- Used by 2+ features → move to `shared/`

---

### RULE-ARCH-03 · Naming Conventions

| Artefact            | Convention              | Example                  |
|---------------------|-------------------------|--------------------------|
| Component file      | PascalCase              | `UserProfile.vue`        |
| Composable file     | camelCase + `use`       | `useUser.ts`             |
| Service file        | camelCase + Service     | `userService.ts`         |
| API module file     | camelCase + Api         | `userApi.ts`             |
| Store file          | camelCase + Store       | `useUserStore.ts`        |
| Types file          | camelCase + .types      | `user.types.ts`          |
| Constants file      | camelCase + .consts     | `user.consts.ts`         |
| Interface           | PascalCase              | `interface User {}`      |
| Type alias          | PascalCase              | `type UserId = number`   |
| Constants           | UPPER_SNAKE_CASE        | `const MAX_RETRY = 3`    |
| Event handlers      | camelCase + `handle`    | `handleSubmit`           |

---

# PART 2 — COMPONENTS

---

### RULE-COMP-01 · Always Use `<script setup>` [CRITICAL]

```vue
<!-- ✅ REQUIRED -->
<script setup lang="ts">
const props = defineProps<{ userId: number }>()
</script>

<!-- ❌ FORBIDDEN -->
<script lang="ts">
export default defineComponent({ ... })
</script>
```

---

### RULE-COMP-02 · Components Are UI-Only [CRITICAL]

**A component must not contain:**
- Business logic
- API calls (raw `fetch` or `apiClient`)
- Data transformation (`filter`, `map`, `reduce` on domain data)
- Complex conditionals about domain rules

**Decision test:** If the code would survive a UI framework change, it belongs in a composable or service — not in a component.

```vue
<!-- ❌ VIOLATION: business logic in component -->
<script setup lang="ts">
const activeUsers = users.value.filter(u => u.role !== 'banned' && u.verified)
</script>

<!-- ✅ CORRECT: delegate to composable -->
<script setup lang="ts">
const { activeUsers } = useUserList()
</script>
```

---

### RULE-COMP-03 · Typed Props and Emits [CRITICAL]

```ts
// ✅ REQUIRED
const props = defineProps<{
  userId: number
  label?: string
}>()

const emit = defineEmits<{
  (e: 'save', value: User): void
  (e: 'cancel'): void
}>()

// ❌ FORBIDDEN — untyped props
const props = defineProps(['userId', 'label'])
```

---

### RULE-COMP-04 · Component Internal Order

Organize component code in this consistent order for readability:

```vue
<script setup lang="ts">
// 1. Props and emits
const props = defineProps<{ userId: number }>()
const emit = defineEmits<{ (e: 'save'): void }>()

// 2. Store access
const userStore = useUserStore()
const { currentUser } = storeToRefs(userStore)

// 3. Data fetching (TanStack Query)
const userQuery = useQuery(api.user.detail(toRef(props, 'userId')))
const updateMutation = useMutation(api.user.update())

// 4. Additional composable calls
const { clipboard } = useCopyToClipboard()

// 5. Derived / computed state
const displayName = computed(() => userQuery.data?.name ?? 'Unknown')

// 6. Event handlers
const handleSave = (data: UpdateUserDto) => {
  updateMutation.mutate({ id: props.userId, data })
}

// 7. Watchers and lifecycle (keep minimal — prefer composables)
onMounted(() => {
  // only for things that cannot go in a composable
})
</script>
```

---

### RULE-COMP-05 · Early Return Pattern for Conditional Rendering

Use early returns to reduce nesting and handle loading/error states cleanly.

```vue
<!-- ✅ CORRECT: early returns, minimal nesting -->
<template>
  <AppSpinner v-if="userQuery.isLoading" />
  <AppError v-else-if="userQuery.isError" :message="userQuery.error?.message" />
  <AppEmpty v-else-if="!userQuery.data" message="No user found" />
  <UserCard v-else :user="userQuery.data" />
</template>

<!-- ❌ VIOLATION: deeply nested ternaries -->
<template>
  <div>
    <template v-if="userQuery.isLoading"><AppSpinner /></template>
    <template v-else>
      <template v-if="userQuery.isError">...</template>
      <template v-else>
        <template v-if="!userQuery.data">...</template>
        <template v-else><UserCard /></template>
      </template>
    </template>
  </div>
</template>
```

---

### RULE-COMP-06 · Component Size Limit

- Hard limit: **300 lines** per `.vue` file
- Soft limit: **200 lines** — above this, consider splitting
- If a component has >5 props OR >4 emits, it likely needs to be split

---

### RULE-COMP-07 · No Inline Arrow Functions in Templates

```vue
<!-- ❌ VIOLATION: new function created every render -->
<button @click="() => handleDelete(item.id)">Delete</button>

<!-- ✅ CORRECT -->
<button @click="handleDelete(item.id)">Delete</button>
```

---

### RULE-COMP-08 · Never Mutate Props [CRITICAL]

```ts
// ❌ VIOLATION
props.user.name = 'new name'

// ✅ CORRECT
emit('update:user', { ...props.user, name: 'new name' })
```

---

### RULE-COMP-09 · Common Components First [CRITICAL]

All reusable UI primitives must come from `shared/components/common`. Do not create ad-hoc local button/input/select variants inside features.

**Required:**
- Use `AppButton`, `AppInput`, `AppTextarea`, `AppSelect`, `AppCheckbox`, `AppDialog`, etc. from `@/shared/components/common`
- Add new primitives to `shared/components/common` when a use-case cannot be handled by existing API
- Keep visual consistency (size, spacing, focus ring, disabled state) inside the common component, not per-feature

**Forbidden:**
- Defining feature-local primitive clones such as `UserButton.vue`, `ProfileInput.vue` when `AppButton`/`AppInput` can be reused
- Styling raw HTML controls repeatedly in feature components
- Importing third-party UI primitives directly in feature components

```vue
<!-- ❌ VIOLATION: feature-local primitive + repeated styling -->
<template>
  <button class="rounded-md bg-blue-600 px-4 py-2 text-white">Save</button>
  <input class="h-10 w-full rounded border px-3" />
</template>

<!-- ✅ CORRECT: consume common primitives -->
<script setup lang="ts">
import { AppButton, AppInput } from '@/shared/components/common'
</script>

<template>
  <AppButton variant="primary">Save</AppButton>
  <AppInput placeholder="Enter value" />
</template>
```

---

### RULE-COMP-10 · Headless UI via Common Wrappers Only [CRITICAL]

`@headlessui/vue` is the approved headless primitive library. It must be used only inside `shared/components/common` wrappers, never directly in feature code.

```vue
<!-- ❌ VIOLATION: direct Headless UI usage in a feature component -->
<script setup lang="ts">
import { Dialog, DialogPanel } from '@headlessui/vue'
</script>

<!-- ✅ CORRECT: feature imports common wrapper -->
<script setup lang="ts">
import { AppDialog } from '@/shared/components/common'
</script>

<template>
  <AppDialog :open="isOpen" title="Confirm delete" @close="closeDialog">
    ...
  </AppDialog>
</template>
```

**Rule:** when introducing a new headless primitive (e.g. Combobox, Listbox, Menu), first implement/extend the corresponding `App*` component in `shared/components/common`, then consume that wrapper in features.

---

### RULE-COMP-11 · Common Component Contract

Every component in `shared/components/common` must follow:
- Typed props + emits (RULE-COMP-03)
- Accessibility defaults (keyboard nav, ARIA attrs, visible focus)
- Unified API surface (`size`, `variant`, `disabled`, `loading` where applicable)
- No business/domain logic

Example structure:
```
shared/components/common/
  AppButton.vue
  AppInput.vue
  AppTextarea.vue
  AppSelect.vue
  AppDialog.vue
  index.ts
```

---

# PART 3 — COMPOSABLES

---

### RULE-USE-01 · Composable Structure Contract

Every composable must follow this structure:

```ts
// ✅ CANONICAL PATTERN (for cases not using TanStack Query)
export function useFeatureName() {
  // 1. Reactive state
  const data = ref<DataType | null>(null)
  const loading = ref(false)
  const error = ref<string | null>(null)

  // 2. Actions
  async function fetchData(id: number) {
    try {
      loading.value = true
      error.value = null
      data.value = await featureService.get(id)
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Unknown error'
    } finally {
      loading.value = false
    }
  }

  // 3. Explicit return — never return entire scope
  return { data, loading, error, fetchData }
}
```

**Rules:**
- Must start with `use`
- One responsibility per composable (Single Responsibility)
- Must always return an explicit named object
- No DOM manipulation inside composables
- No UI-specific logic (e.g. `alert`, `confirm`, `document.querySelector`)

---

### RULE-USE-02 · Avoid Destructuring Reactive Return Values [CRITICAL]

```ts
// ❌ VIOLATION: loses reactivity silently
const { user } = useUser()   // if user is a ref, this is safe; if it is a raw value, it is not

// ✅ CORRECT: always use storeToRefs for stores
const { user } = storeToRefs(useUserStore())

// ✅ CORRECT: for TanStack Query, access via the query object — never destructure
const userQuery = useQuery(api.user.detail(userId))
// use: userQuery.data, userQuery.isLoading, userQuery.error
// NOT: const { data, isLoading } = useQuery(...)
```

**Rule:** When consuming a composable, always verify which properties are refs vs raw values before destructuring.

---

### RULE-USE-03 · Keep Composables Focused

```ts
// ❌ VIOLATION: one composable doing too much
export function useUserPage() {
  // auth logic + user data fetching + form state + permissions + URL state
}

// ✅ CORRECT: one composable, one responsibility
export function useUserData(id: Ref<number>) { ... }
export function useUserPermissions(user: Ref<User>) { ... }
export function useUserForm(user: Ref<User>) { ... }
```

---

# PART 4 — SERVICES & API CLIENT

---

### RULE-SVC-01 · Service Layer Contract [CRITICAL]

Services are plain async functions with no Vue reactivity. They handle only HTTP communication.

```ts
// ✅ REQUIRED PATTERN — userService.ts
import type { User, UpdateUserDto } from './user.types'
import { apiClient } from '@/shared/lib/apiClient'

export async function getUser(id: number): Promise<User> {
  return apiClient.get<User>(`/users/${id}`)
}

export async function updateUser(id: number, payload: UpdateUserDto): Promise<User> {
  return apiClient.put<User>(`/users/${id}`, payload)
}

export async function deleteUser(id: number): Promise<void> {
  return apiClient.delete(`/users/${id}`)
}
```

**Rules:**
- Raw `fetch` calls are forbidden outside of `apiClient.ts`
- Always return typed data — never return `any`
- Services are pure async functions — no `ref`, `reactive`, `computed`
- Services let errors propagate — error handling belongs in the calling composable

---

### RULE-SVC-02 · API Client Setup

Centralise all HTTP configuration in `shared/lib/apiClient.ts`. This is the **only** place in the codebase that calls `fetch` directly.

The client wraps native `fetch` to provide:
- Base URL injection
- Auth header injection
- Typed JSON parsing
- Centralised error normalisation

```ts
// shared/lib/apiClient.ts

const BASE_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8080'

// Custom error class so callers can distinguish HTTP errors from network errors
export class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly body: unknown,
    message: string,
  ) {
    super(message)
    this.name = 'ApiError'
  }
}

function getAuthHeaders(): HeadersInit {
  const token = localStorage.getItem('token')
  return token ? { Authorization: `Bearer ${token}` } : {}
}

async function request<T>(
  method: string,
  path: string,
  options: {
    body?: unknown
    params?: Record<string, string | number | boolean | undefined>
    signal?: AbortSignal
  } = {},
): Promise<T> {
  const url = new URL(path, BASE_URL)

  if (options.params) {
    for (const [key, value] of Object.entries(options.params)) {
      if (value !== undefined) url.searchParams.set(key, String(value))
    }
  }

  const response = await fetch(url, {
    method,
    signal: options.signal,
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/json',
      ...getAuthHeaders(),
    },
    body: options.body !== undefined ? JSON.stringify(options.body) : undefined,
  })

  if (!response.ok) {
    const body = await response.json().catch(() => null)
    throw new ApiError(
      response.status,
      body,
      body?.message ?? `HTTP ${response.status} ${response.statusText}`,
    )
  }

  // 204 No Content
  if (response.status === 204) return undefined as T

  return response.json() as Promise<T>
}

export const apiClient = {
  get: <T>(path: string, options?: { params?: Record<string, string | number | boolean | undefined>; signal?: AbortSignal }) =>
    request<T>('GET', path, options),

  post: <T>(path: string, body?: unknown, options?: { signal?: AbortSignal }) =>
    request<T>('POST', path, { body, ...options }),

  put: <T>(path: string, body?: unknown, options?: { signal?: AbortSignal }) =>
    request<T>('PUT', path, { body, ...options }),

  patch: <T>(path: string, body?: unknown, options?: { signal?: AbortSignal }) =>
    request<T>('PATCH', path, { body, ...options }),

  delete: <T = void>(path: string, options?: { signal?: AbortSignal }) =>
    request<T>('DELETE', path, options),
}
```

---

# PART 5 — DATA FETCHING (TANSTACK QUERY)

TanStack Query is the **primary tool for server state**. It replaces manual `ref` + `watch` + service-call patterns for all data that comes from the server.

---

### RULE-QUERY-01 · Use TanStack Query for All Server State [CRITICAL]

```ts
// ❌ VIOLATION: manual server state management
export function useUser(id: number) {
  const user = ref<User | null>(null)
  const loading = ref(false)
  const error = ref<string | null>(null)

  watch(() => id, async (newId) => {
    loading.value = true
    try {
      user.value = await userService.getUser(newId)
    } catch (e) {
      error.value = 'Failed'
    } finally {
      loading.value = false
    }
  }, { immediate: true })

  return { user, loading, error }
}

// ✅ CORRECT: TanStack Query handles caching, loading, error, background sync
import { useQuery } from '@tanstack/vue-query'

const userQuery = useQuery(api.user.detail(userId))
// userQuery.data, userQuery.isLoading, userQuery.isError are all handled
```

---

### RULE-QUERY-02 · API Module Structure with queryOptions

Organise API calls as class-based modules that return `queryOptions` and `mutationOptions`. This centralises query keys and query functions for easy reuse and cache invalidation.

```ts
// features/user/userApi.ts
import { queryOptions, mutationOptions, keepPreviousData } from '@tanstack/vue-query'
import type { MaybeRef } from 'vue'
import { toValue } from 'vue'
import type { ApiClient } from '@/shared/lib/apiClient'
import type { User, UpdateUserDto } from './user.types'

export class UserApi {
  private readonly BASE = '/users'

  constructor(private readonly client: ApiClient) {}

  list(params: { search?: string; page?: number }) {
    return queryOptions({
      queryKey: [this.BASE, 'list', params],
      queryFn: ({ signal }) =>
        this.client.get<User[]>(this.BASE, { params, signal }),
      placeholderData: keepPreviousData,    // prevents layout shift on filter/page change
    })
  }

  detail(id: MaybeRef<number>) {
    return queryOptions({
      queryKey: [this.BASE, 'detail', id],
      queryFn: ({ signal }) =>
        this.client.get<User>(`${this.BASE}/${toValue(id)}`, { signal }),
    })
  }

  update() {
    return mutationOptions({
      mutationFn: ({ id, data }: { id: number; data: UpdateUserDto }) =>
        this.client.put<User>(`${this.BASE}/${id}`, data),
    })
  }

  delete() {
    return mutationOptions({
      mutationFn: (id: number) => this.client.delete(`${this.BASE}/${id}`),
    })
  }
}
```

```ts
// shared/lib/api.ts — register all API modules
import { apiClient } from './apiClient'
import { UserApi } from '@/features/user/userApi'
import { PostApi } from '@/features/post/postApi'

export const api = {
  user: new UserApi(apiClient),
  post: new PostApi(apiClient),
}
```

Also export the `ApiClient` type from `apiClient.ts` for use in API module constructors:

```ts
// shared/lib/apiClient.ts — add at the bottom
export type ApiClient = typeof apiClient
```

---

### RULE-QUERY-03 · Query vs Mutation Decision Rule

| Action | Use |
|--------|-----|
| Read data (GET) | `useQuery` |
| Create / Update / Delete | `useMutation` |
| User-triggered export (click to download) | `useMutation` — even though no data is mutated |
| Paginated or filtered lists | `useQuery` with `placeholderData: keepPreviousData` |

**Decision rule:** If data loading is triggered by a **click or submit event**, use `useMutation`. If data loads automatically based on component state or URL params, use `useQuery`.

---

### RULE-QUERY-04 · Using Queries in Components

```vue
<script setup lang="ts">
import { useQuery, useMutation } from '@tanstack/vue-query'
import { api } from '@/shared/lib/api'

const props = defineProps<{ userId: number }>()

const userQuery = useQuery(api.user.detail(toRef(props, 'userId')))
const updateMutation = useMutation(api.user.update())

const handleSave = (data: UpdateUserDto) => {
  updateMutation.mutate(
    { id: props.userId, data },
    { onSuccess: () => toast.success('Saved') }
  )
}
</script>

<template>
  <AppSpinner v-if="userQuery.isLoading" />
  <AppError v-else-if="userQuery.isError" :message="userQuery.error?.message" />
  <UserForm
    v-else
    :user="userQuery.data"
    :is-saving="updateMutation.isPending"
    @save="handleSave"
  />
</template>
```

**Rules:**
- Access query properties via the query object: `userQuery.data`, `userQuery.isLoading`
- Do NOT destructure the query result: `const { data, isLoading } = useQuery(...)` loses context when multiple queries exist in the same component

---

### RULE-QUERY-05 · Loading State Handling

There are three distinct loading states — use them differently:

| State | When `true` | Correct UI response |
|-------|------------|---------------------|
| `isLoading` | First fetch ever (no cached data) | Full skeleton or spinner — block the content area |
| `isFetching` | Any background refresh (pagination, filter change, refetch) | Lightweight NProgress bar — keep existing content visible |
| mutation `isPending` | Mutation running | Disable submit button OR wrap form with `LoadingOverlay` |

```vue
<script setup lang="ts">
const postsQuery = useQuery({
  ...api.post.list({ search: searchQuery.value }),
  placeholderData: keepPreviousData,
})

// Lightweight bar during background refetches — does not block UI
useNProgress({ isFetching: postsQuery.isFetching })
</script>

<template>
  <!-- First load only: full spinner -->
  <AppSpinner v-if="postsQuery.isLoading" />

  <!-- Data available (may be refreshing in background): always show content -->
  <PostList v-else :posts="postsQuery.data" />
</template>
```

```vue
<!-- Mutation: single action -->
<AppButton :disabled="deleteMutation.isPending" @click="handleDelete">
  Delete
</AppButton>

<!-- Mutation: form submission -->
<LoadingOverlay :is-loading="saveMutation.isPending">
  <UserForm @submit="handleSave" />
</LoadingOverlay>
```

---

### RULE-QUERY-06 · Pass `signal` for Cancellable Requests

Always pass `signal` in queries where the `queryKey` changes frequently (search, pagination, filters). The `apiClient` forwards the signal to `fetch`, which cancels the in-flight request when the key changes — preventing race conditions and wasted bandwidth.

```ts
list(params: { search?: string; page?: number }) {
  return queryOptions({
    queryKey: [this.BASE, 'list', params],
    queryFn: ({ signal }) =>                              // ✅ always pass signal
      this.client.get<User[]>(this.BASE, { params, signal }),
    placeholderData: keepPreviousData,
  })
}
```

The `apiClient.get` signature accepts `signal` and forwards it directly to `fetch`. Cancelled requests throw an `AbortError` which TanStack Query ignores automatically.

---

### RULE-QUERY-07 · Data Invalidation Strategy

**Default: invalidate all queries after every mutation.** This is the pragmatic choice for most applications — simpler, more reliable, prevents stale UI everywhere.

```ts
// shared/lib/queryClient.ts
import { QueryClient, MutationCache, matchQuery } from '@tanstack/vue-query'

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 1,
      refetchOnWindowFocus: false,
      staleTime: 1000 * 60,       // 1 minute
    },
  },
  mutationCache: new MutationCache({
    onSuccess: async (_data, _variables, _context, mutation) => {
      const invalidates = mutation.meta?.invalidates as string[][] | undefined
      await queryClient.invalidateQueries(
        invalidates
          ? { predicate: (query) => invalidates.some((key) => matchQuery({ queryKey: key }, query)) }
          : undefined   // no meta = invalidate everything
      )
    },
  }),
})
```

**Opt-in fine-grained invalidation (only when needed):**

```ts
useMutation({
  ...api.label.update(),
  meta: {
    invalidates: [['labels'], ['issues']],
  },
})
```

**Rule:** Start with broad invalidation. Introduce fine-grained targeting only when you have a measured performance reason to do so.

---

### RULE-QUERY-08 · Optimistic UI

Use optimistic updates only for actions that almost always succeed (toggles, quick status changes). Failed optimistic updates cause a worse UX than no optimism at all.

```ts
const toggleMutation = useMutation({
  mutationFn: (id: number) => userService.toggleActive(id),
  onMutate: async (id) => {
    await queryClient.cancelQueries({ queryKey: ['/users', 'list'] })
    const previous = queryClient.getQueryData(['/users', 'list'])

    queryClient.setQueryData(['/users', 'list'], (old: User[]) =>
      old.map(u => u.id === id ? { ...u, active: !u.active } : u)
    )

    return { previous }
  },
  onError: (_err, _id, context) => {
    queryClient.setQueryData(['/users', 'list'], context?.previous)
  },
})
```

---

# PART 6 — STATE MANAGEMENT (PINIA)

Use Pinia **only** for state that is:
1. Shared across multiple unrelated components, AND
2. Not appropriate for URL state (see PHIL-03), AND
3. Not server state (which belongs in TanStack Query)

---

### RULE-STORE-01 · Use Setup Store Syntax

```ts
// ✅ REQUIRED: Setup store pattern
export const useUserStore = defineStore('user', () => {
  const user = ref<User | null>(null)
  const isAuthenticated = computed(() => user.value !== null)

  function setUser(u: User) { user.value = u }
  function clearUser() { user.value = null }

  return { user, isAuthenticated, setUser, clearUser }
})

// ❌ FORBIDDEN: Options store pattern
export const useUserStore = defineStore('user', {
  state: () => ({ user: null }),
  // ...
})
```

---

### RULE-STORE-02 · Store Access Rules

```ts
// ✅ CORRECT: use storeToRefs for reactive state
const store = useUserStore()
const { user, isAuthenticated } = storeToRefs(store)
const { setUser, clearUser } = store   // actions: destructure directly (not reactive)

// ❌ VIOLATION: direct destructure loses reactivity silently
const { user } = useUserStore()
```

---

# PART 7 — TYPESCRIPT

---

### RULE-TS-01 · No `any` [CRITICAL]

```ts
// ❌ FORBIDDEN
function process(data: any) {}

// ✅ CORRECT: use unknown and narrow
function process(data: unknown) {
  if (typeof data === 'string') { ... }
}

// ✅ CORRECT: use generics
function useFetch<T>(url: string): Promise<T> { ... }
```

**Exception:** `shallowRef<any>` is allowed only for third-party library instances (chart instances, editor instances) where the library provides no types.

---

### RULE-TS-02 · Interface for Models, Type for Aliases

```ts
// ✅ Domain models → interface
interface User {
  id: number
  name: string
  email: string
}

// ✅ Aliases, unions, computed types → type
type UserId = number
type UserRole = 'admin' | 'viewer' | 'editor'
type ApiResponse<T> = { data: T; status: number }
```

---

### RULE-TS-03 · Centralise Types

- Feature types → `[feature].types.ts` inside the feature folder
- API contract types → `api.types.ts` in `shared/`
- Never define types inline inside `.vue` files unless they are component-local prop shapes

---

# PART 8 — VUEUSE

---

### RULE-VU-01 · Always Wrap VueUse [CRITICAL]

```ts
// ❌ FORBIDDEN: direct VueUse in component
const token = useLocalStorage('token', null)

// ✅ REQUIRED: wrap in composable
export function useAuthStorage() {
  const token = useLocalStorage<string | null>('token', null)
  function clear() { token.value = null }
  return { token, clear }
}
```

---

### RULE-VU-02 · VueUse Is Infrastructure, Not Domain Logic

VueUse handles **how** (browser APIs, events, storage). Composables handle **what** (business rules, domain logic).

```ts
// ❌ VIOLATION: VueUse mixed with business logic
export function useAuth() {
  const token = useLocalStorage('token', null)
  // validation logic, role checks, API calls...
}

// ✅ CORRECT: each layer has one responsibility
// useAuthStorage.ts → only storage via VueUse
// useAuth.ts → imports useAuthStorage, contains domain logic
```

---

### RULE-VU-03 · VueUse Decision Table

| Need                          | VueUse Solution                   | Use? |
|-------------------------------|-----------------------------------|------|
| localStorage / sessionStorage | `useLocalStorage`                 | ✅   |
| DOM event listeners           | `useEventListener`                | ✅   |
| Debounce                      | `useDebounceFn`                   | ✅   |
| Throttle                      | `useThrottleFn`                   | ✅   |
| Window size / breakpoints     | `useWindowSize`, `useBreakpoints` | ✅   |
| Dark mode                     | `useDark`                         | ✅   |
| Clipboard                     | `useClipboard`                    | ✅   |
| API calls / server state      | —                                 | ❌   |
| Business rule validation      | —                                 | ❌   |
| Complex async workflows       | —                                 | ❌   |

---

# PART 9 — PERFORMANCE

---

### RULE-PERF-01 · Template Must Contain No Computation

```vue
<!-- ❌ VIOLATION -->
<div>{{ items.filter(i => i.active).map(i => i.name).join(', ') }}</div>

<!-- ✅ CORRECT -->
<div>{{ activeItemNames }}</div>

<script setup lang="ts">
const activeItemNames = computed(() =>
  items.value.filter(i => i.active).map(i => i.name).join(', ')
)
</script>
```

---

### RULE-PERF-02 · Key Strategy [CRITICAL]

```vue
<!-- ❌ FORBIDDEN: index as key causes DOM bugs and broken animations -->
<div v-for="item in list" :key="index">

<!-- ✅ REQUIRED: stable unique ID -->
<div v-for="item in list" :key="item.id">
```

---

### RULE-PERF-03 · `v-memo` Usage

Use `v-memo` only when: (1) the list has >50 items AND (2) each item renders a non-trivial subtree.

```vue
<div v-for="item in list" :key="item.id" v-memo="[item.id, item.status]">
  <HeavyItemCard :item="item" />
</div>
```

Dependencies must be **primitive** and **minimal**. Never pass objects as `v-memo` dependencies.

---

### RULE-PERF-04 · `shallowRef` for Non-Reactive Objects

```ts
// ✅ CORRECT: third-party instances should not be deep-reactive
const chartInstance = shallowRef<ChartJS | null>(null)

// ❌ VIOLATION: unnecessary deep reactivity
const chartInstance = ref<ChartJS | null>(null)
```

---

### RULE-PERF-05 · `v-if` vs `v-show`

| Toggle frequency | Directive |
|-----------------|-----------|
| Rare (auth gates, feature flags) | `v-if` |
| Frequent (tabs, accordions, tooltips) | `v-show` |

---

### RULE-PERF-06 · `watch` vs `watchEffect`

```ts
// ✅ PREFERRED: explicit dependencies, easy to trace
watch(userId, (id) => fetchUser(id))

// ⚠️ Only when dependencies are truly dynamic or unknown
watchEffect(() => {
  if (userId.value) fetchUser(userId.value)
})
```

---

# PART 10 — ERROR HANDLING

---

### RULE-ERR-01 · Standard Async Pattern for Manual State [CRITICAL]

For composables that do NOT use TanStack Query, every async action must follow this pattern. Note that `ApiError` (thrown by `apiClient`) is an `Error` subclass and is caught correctly by `instanceof Error`.

```ts
const loading = ref(false)
const error = ref<string | null>(null)

async function fetchData(id: number) {
  try {
    loading.value = true
    error.value = null              // reset on each call
    data.value = await someService.get(id)
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Unexpected error'
  } finally {
    loading.value = false           // MUST be in finally, not in try
  }
}
```

**Rules:**
- `loading.value = false` must always be in `finally`, never only in `try`
- `error.value = null` must be reset at the start of each call
- Never swallow errors silently — empty `catch` blocks are forbidden

---

# PART 11 — ANTI-PATTERN REFERENCE

---

### Hard Violations [CRITICAL] — Must Never Appear in Output

| ID | Anti-Pattern | Why |
|----|-------------|-----|
| AP-01 | `any` type | Breaks type safety |
| AP-02 | Prop mutation | Breaks unidirectional data flow |
| AP-03 | Raw `fetch` / `apiClient` call in component | Violates layer separation |
| AP-04 | Raw `fetch` / `apiClient` call in store | Violates layer separation |
| AP-05 | `:key="index"` in `v-for` | Causes DOM diffing bugs |
| AP-06 | Business logic in component `<script setup>` | Violates component contract |
| AP-07 | VueUse called directly in component | Violates VueUse wrapping rule |
| AP-08 | `loading = false` only in `try` block | Leaves loading stuck on error |
| AP-09 | Reactive destructuring without `storeToRefs` or ref-awareness | Silently loses reactivity |
| AP-10 | Global event bus (`emitter.on`, `emitter.emit`) | Creates untraceable coupling |
| AP-11 | Manual `ref`+`watch`+service pattern for server data | Use TanStack Query instead |
| AP-12 | Destructuring TanStack Query result (`const { data } = useQuery(...)`) | Loses context with multiple queries; use `query.data` |
| AP-13 | Pinia for URL-appropriate state (search, filters, pagination) | Use `vue-router` query params instead |
| AP-14 | Using `isFetching` to block the UI with a full spinner | `isFetching` = background indicator only, never blocks content |
| AP-15 | Inline Zod schema defined inside `<script setup>` without extracting types | Schema and inferred type must live in `*.types.ts` |
| AP-16 | Manual validation logic (`if (!email.includes('@'))`) when a Zod schema exists | Always delegate field validation to the Zod schema via `toTypedSchema` |
| AP-17 | Calling `setErrors` on every API error without distinguishing field vs. general errors | Field-specific errors go to `setErrors`; general errors go to toast |
| AP-18 | Accessing `values.someField` directly in template for conditional logic | Use a `computed` that reads from `values` |
| AP-19 | Direct import/use of `@headlessui/vue` (or other UI primitive libs) inside `features/*` | UI primitives must be wrapped in `shared/components/common` first |
| AP-20 | Creating feature-local primitive UI components (`*Button`, `*Input`, `*Dialog`) without extending common components | Reuse or extend `App*` components in `shared/components/common` |

### Soft Violations — Flag and Recommend Fix

| ID | Anti-Pattern | Recommendation |
|----|-------------|----------------|
| SP-01 | Component >300 lines | Split into smaller components |
| SP-02 | Props >7 | Consider grouping or splitting component |
| SP-03 | `watchEffect` with known dependencies | Replace with `watch` |
| SP-04 | Objects as `v-memo` dependencies | Use primitive values only |
| SP-05 | `defineExpose` used broadly | Limit to input focus / scroll / clear only |
| SP-06 | Fine-grained query invalidation with no measured reason | Use invalidate-all as the default |
| SP-07 | Optimistic UI on low-confidence mutations | Only use for actions that almost always succeed |
| SP-08 | List query without `placeholderData: keepPreviousData` | Add to prevent layout shift on filter/page change |
| SP-09 | Cancellable query without `signal` | Pass `signal` from `queryFn` to `apiClient` to enable request cancellation |
| SP-10 | Large form (>6 fields) defined entirely in one component | Split into sub-section components using `useFormContext` |
| SP-11 | `useFieldArray` used without a stable `:key` on each row | Always use the `id` property returned by `useFieldArray` |

---

# PART 12 — AI AGENT INSTRUCTIONS

If you are an AI agent generating or reviewing Vue 3 code, follow this protocol:

### Before Generating Code

1. Identify which layer the code belongs to: Component / Composable / Service / Store / Types
2. Determine if the data is **server state** (use TanStack Query) or **client state** (Pinia or URL params)
3. Apply the rules for that layer exclusively
4. Ensure all types are explicit — no `any`, no implicit `any` from missing generics

### While Generating Code

1. Start with types/interfaces, then implement logic
2. For server data → use TanStack Query (`useQuery`, `useMutation`) — never manual ref+watch
3. For manual async → apply RULE-ERR-01 (loading/error/finally pattern)
4. For every composable → return an explicit named object
5. Do not call `fetch` directly or import `apiClient` outside service files and API modules
6. For paginated/filtered lists → always include `placeholderData: keepPreviousData` and pass `signal`
7. For forms → always use VeeValidate + Zod via `toTypedSchema` (see PART 13)

### After Generating Code — Self-Review Checklist

- [ ] No `any` types anywhere
- [ ] No prop mutations
- [ ] No API calls outside service layer
- [ ] All composables start with `use`
- [ ] All props/emits are typed with generics
- [ ] All `v-for` have stable `:key` values (not index)
- [ ] Server state uses TanStack Query, not manual ref+watch
- [ ] TanStack Query results accessed as `query.data`, not destructured
- [ ] `loading.value = false` is in `finally` (for manual async only)
- [ ] All VueUse calls are wrapped in composables
- [ ] Destructured store values use `storeToRefs`
- [ ] Template contains no inline computation
- [ ] URL state used for search/filter/pagination — not Pinia
- [ ] List queries include `placeholderData: keepPreviousData`
- [ ] Queries with frequently-changing keys pass `signal`
- [ ] Forms use VeeValidate + Zod; schema defined in `*.types.ts`; types inferred via `z.infer`
- [ ] Field arrays use the `id` from `useFieldArray` as the `:key`
- [ ] Server errors mapped to fields via `setErrors`; unrecognised errors shown as toast
- [ ] Feature UI consumes `App*` components from `shared/components/common` instead of raw primitives
- [ ] `@headlessui/vue` is only used inside common component wrappers

### When Reviewing Existing Code

- Flag every item in the Hard Violations list (AP-01 through AP-18) as a **blocking issue**
- Flag every item in the Soft Violations list (SP-01 through SP-11) as a **non-blocking recommendation**
- Reference rule IDs in feedback (e.g. "Violation of RULE-QUERY-01")

---

# PART 13 — FORM MANAGEMENT (VEEVALIDATE + ZOD)

VeeValidate with Zod is the **mandatory solution for all forms**. It replaces manual `ref`-based field state, ad-hoc validation logic, and direct error management.

**Required packages:**
```bash
pnpm add vee-validate @vee-validate/zod zod @headlessui/vue
```

**Mental model:**
```
Zod Schema (shape + rules)
    ↓  toTypedSchema()
useForm (VeeValidate) ← single source of truth for values + errors
    ↓  defineField / useFieldArray
Field bindings → template inputs
    ↓  handleSubmit
useMutation (TanStack Query) → API call
    ↓  onError: setErrors / toast
User sees inline errors or toast
```

---

### RULE-FORM-01 · Always Use VeeValidate + Zod [CRITICAL]

Manual validation logic (`if (!email.includes('@'))`, hand-rolled `errors` refs) is **forbidden** when VeeValidate is available.

```ts
// ❌ FORBIDDEN: manual validation
const email = ref('')
const emailError = ref('')

function validate() {
  if (!email.value.includes('@')) {
    emailError.value = 'Invalid email'
    return false
  }
  return true
}

// ✅ REQUIRED: schema-driven validation
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const schema = toTypedSchema(z.object({
  email: z.string().email(),
}))

const { defineField, handleSubmit, errors } = useForm({ validationSchema: schema })
```

---

### RULE-FORM-02 · Schema and Types in `*.types.ts` [CRITICAL]

**Intent:** Keep schemas co-located with domain types. The component only imports the schema — it never defines it inline.

```ts
// features/auth/auth.types.ts

import { z } from 'zod'

// ✅ Schema defined in types file
export const signUpSchema = z.object({
  email: z.string().email('Invalid email address'),
  name:  z.string().min(2, 'Name must be at least 2 characters'),
})

// ✅ Type inferred from schema — single source of truth
export type SignUpFormValues = z.infer<typeof signUpSchema>
```

```vue
<!-- ❌ VIOLATION: schema defined inline inside the component -->
<script setup lang="ts">
const schema = z.object({ email: z.string().email() })
</script>

<!-- ✅ CORRECT: import from types file -->
<script setup lang="ts">
import { signUpSchema, type SignUpFormValues } from './auth.types'
</script>
```

---

### RULE-FORM-03 · Basic Form Pattern

The canonical structure for any form in this project.

```ts
// features/auth/auth.types.ts
import { z } from 'zod'

export const signUpSchema = z.object({
  email: z.string().email('Invalid email'),
  name:  z.string().min(2, 'At least 2 characters'),
})

export type SignUpFormValues = z.infer<typeof signUpSchema>
```

```vue
<!-- features/auth/SignUpForm.vue -->
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { AppButton, AppInput } from '@/shared/components/common'
import { signUpSchema, type SignUpFormValues } from './auth.types'

const { defineField, handleSubmit, errors } = useForm<SignUpFormValues>({
  validationSchema: toTypedSchema(signUpSchema),
  initialValues: { email: '', name: '' },
})

// defineField returns [modelValue, inputProps] — spread inputProps on the input
const [email, emailProps] = defineField('email')
const [name, nameProps]   = defineField('name')

const onSubmit = handleSubmit((values) => {
  // values is fully typed as SignUpFormValues
  console.log(values)
})
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <h2 class="text-xl font-semibold">Sign up</h2>

    <div class="form-item">
      <label>Email</label>
      <AppInput v-model="email" v-bind="emailProps" placeholder="Enter your email" />
      <span class="form-error">{{ errors.email }}</span>
    </div>

    <div class="form-item">
      <label>Name</label>
      <AppInput v-model="name" v-bind="nameProps" placeholder="Enter your name" />
      <span class="form-error">{{ errors.name }}</span>
    </div>

    <AppButton type="submit" class="w-full">Sign up</AppButton>
  </form>
</template>
```

**Rules:**
- Always call `useForm` with an explicit generic matching the inferred Zod type
- Always provide `initialValues` — never let fields start as `undefined`
- Use `defineField` for each field — it returns a reactive model value and input binding props
- Use `handleSubmit` as the submit handler — it runs validation before calling `onSubmit`
- Display errors via `errors.fieldName` — never maintain a separate errors ref

---

### RULE-FORM-04 · Form with Loading (Mutation Integration)

Forms that submit data must integrate with TanStack Query's `useMutation`. Wrap the form body in `<LoadingOverlay>` and pass `mutation.isPending`.

```vue
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { useMutation } from '@tanstack/vue-query'
import { api } from '@/shared/lib/api'
import { AppButton, AppInput } from '@/shared/components/common'
import { signUpSchema, type SignUpFormValues } from './auth.types'

const { defineField, handleSubmit, errors } = useForm<SignUpFormValues>({
  validationSchema: toTypedSchema(signUpSchema),
  initialValues: { email: '', name: '' },
})

const [email, emailProps] = defineField('email')
const [name, nameProps]   = defineField('name')

const signUpMutation = useMutation(api.auth.signUp())

const onSubmit = handleSubmit((values) => {
  signUpMutation.mutate(values, {
    onSuccess: () => toast.success('Account created!'),
  })
})
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <h2 class="text-xl font-semibold">Sign up</h2>

    <!-- LoadingOverlay wraps all fields; submit button stays outside so it is always reachable -->
    <LoadingOverlay :is-loading="signUpMutation.isPending">
      <div class="grid gap-4">
        <div class="form-item">
          <label>Email</label>
          <AppInput v-model="email" v-bind="emailProps" />
          <span class="form-error">{{ errors.email }}</span>
        </div>

        <div class="form-item">
          <label>Name</label>
          <AppInput v-model="name" v-bind="nameProps" />
          <span class="form-error">{{ errors.name }}</span>
        </div>
      </div>
    </LoadingOverlay>

    <AppButton type="submit" :disabled="signUpMutation.isPending" class="w-full">
      Sign up
    </AppButton>
  </form>
</template>
```

**Rules:**
- The submit button must be `:disabled="mutation.isPending"` — always prevent double-submission
- `LoadingOverlay` wraps the **field area only** — the submit button stays outside so the user can see the loading state
- Never use `isSubmitting` from VeeValidate for async loading — use mutation's `isPending` instead, which reflects the actual network request

---

### RULE-FORM-05 · Zod Validation Rules

Use Zod's chainable API for all field constraints. Custom messages must be concise, actionable, and user-facing.

```ts
// auth.types.ts
import { z } from 'zod'

export const registerSchema = z.object({
  email:    z.string().email('Enter a valid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
  age:      z.number({ invalid_type_error: 'Age must be a number' }).min(18, 'Must be 18 or older'),
  website:  z.string().url('Enter a valid URL').optional(),
})

export type RegisterFormValues = z.infer<typeof registerSchema>
```

**Rules:**
- Every `z.string().min(n)` must include a human-readable message as the second argument
- `z.string().email()` must always carry a message — the default Zod message is too technical
- Optional fields use `.optional()` on the Zod field, not nullable inputs
- Never write `z.any()` in a form schema — if the type is unknown, use `z.unknown()` and narrow later

---

### RULE-FORM-06 · Dependent Validation (Cross-Field Rules)

When a field's validity depends on another field's value (e.g. password confirmation), add the cross-field rule at the **schema level** using `.refine()` or `.superRefine()` — never in an imperative `watch`.

```ts
// auth.types.ts
import { z } from 'zod'

export const registerSchema = z.object({
  email:           z.string().email('Enter a valid email'),
  password:        z.string().min(8, 'At least 8 characters'),
  confirmPassword: z.string().min(1, 'Please confirm your password'),
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    message: "Passwords don't match",
    path: ['confirmPassword'],   // error is attached to confirmPassword field
  },
)

export type RegisterFormValues = z.infer<typeof registerSchema>
```

```vue
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { AppButton, AppInput } from '@/shared/components/common'
import { registerSchema, type RegisterFormValues } from './auth.types'

const { defineField, handleSubmit, errors } = useForm<RegisterFormValues>({
  validationSchema: toTypedSchema(registerSchema),
  initialValues: { email: '', password: '', confirmPassword: '' },
})

const [email, emailProps]                       = defineField('email')
const [password, passwordProps]                 = defineField('password')
const [confirmPassword, confirmPasswordProps]   = defineField('confirmPassword')

const onSubmit = handleSubmit((values) => { /* ... */ })
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <div class="form-item">
      <label>Email</label>
      <AppInput v-model="email" v-bind="emailProps" />
      <span class="form-error">{{ errors.email }}</span>
    </div>
    <div class="form-item">
      <label>Password</label>
      <AppInput v-model="password" v-bind="passwordProps" type="password" />
      <span class="form-error">{{ errors.password }}</span>
    </div>
    <div class="form-item">
      <label>Confirm Password</label>
      <AppInput v-model="confirmPassword" v-bind="confirmPasswordProps" type="password" />
      <span class="form-error">{{ errors.confirmPassword }}</span>
    </div>
    <AppButton type="submit">Register</AppButton>
  </form>
</template>
```

**Rules:**
- Cross-field rules live in `.refine()` / `.superRefine()` on the schema — not in `watch` or event handlers
- Always provide `path` in the refine config so VeeValidate attaches the error to the correct field
- VeeValidate re-runs the full schema on every field change, so cross-field errors update automatically

---

### RULE-FORM-07 · Conditional Fields

When fields appear or disappear based on another field's value, read the condition from `values` (VeeValidate's reactive form state) and use `v-if` to mount/unmount the field. Fields that are not mounted are automatically excluded from validation.

```ts
// user.types.ts
import { z } from 'zod'

export enum UserRole { User = 'user', Admin = 'admin' }

export const createUserSchema = z.object({
  role:        z.nativeEnum(UserRole),
  name:        z.string().min(4, 'At least 4 characters'),
  permissions: z.array(z.string()).optional(),
}).refine(
  (data) => data.role !== UserRole.Admin || (data.permissions ?? []).length > 0,
  {
    message: 'Admin users require at least one permission',
    path: ['permissions'],
  },
)

export type CreateUserFormValues = z.infer<typeof createUserSchema>
```

```vue
<script setup lang="ts">
import { computed } from 'vue'
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { AppButton, AppInput, AppSelect } from '@/shared/components/common'
import { createUserSchema, UserRole, type CreateUserFormValues } from './user.types'

const { defineField, handleSubmit, errors, values } = useForm<CreateUserFormValues>({
  validationSchema: toTypedSchema(createUserSchema),
  initialValues: { role: UserRole.User, name: '', permissions: [] },
})

const [role, roleProps]   = defineField('role')
const [name, nameProps]   = defineField('name')
// defineField for permissions is only needed when the field is rendered
const [permissions, permissionsProps] = defineField('permissions')

// ✅ Derive condition from reactive `values` via computed — never inline in template
const isAdmin = computed(() => values.role === UserRole.Admin)

const onSubmit = handleSubmit((formValues) => { /* ... */ })
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <div class="form-item">
      <label>Role</label>
      <AppSelect v-model="role" v-bind="roleProps">
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </AppSelect>
      <span class="form-error">{{ errors.role }}</span>
    </div>

    <div class="form-item">
      <label>Name</label>
      <AppInput v-model="name" v-bind="nameProps" />
      <span class="form-error">{{ errors.name }}</span>
    </div>

    <!-- Conditional field: only mounts (and validates) when role is Admin -->
    <div v-if="isAdmin" class="form-item">
      <label>Permissions</label>
      <!-- Replace with your multi-select component -->
      <PermissionSelector v-model="permissions" v-bind="permissionsProps" />
      <span class="form-error">{{ errors.permissions }}</span>
    </div>

    <AppButton type="submit">Submit</AppButton>
  </form>
</template>
```

**Rules:**
- Read conditional state from `values` returned by `useForm` — never from a separate `ref`
- Wrap the condition in a `computed` — keep template expressions simple (RULE-PERF-01)
- Use `v-if` (not `v-show`) for conditional fields — unmounted fields are excluded from schema validation automatically
- When a conditional field becomes hidden, VeeValidate drops its error and its value resets to `undefined` — account for this in the schema with `.optional()`

---

### RULE-FORM-08 · Field Arrays

Use `useFieldArray` for dynamic lists of grouped fields (e.g. multiple addresses, work history entries).

```ts
// invite.types.ts
import { z } from 'zod'

export const inviteUsersSchema = z.object({
  users: z.array(
    z.object({
      email: z.string().email('Enter a valid email'),
      name:  z.string().min(1, 'Name is required'),
    }),
  ).min(1, 'Add at least one user'),
})

export type InviteUsersFormValues = z.infer<typeof inviteUsersSchema>
```

```vue
<script setup lang="ts">
import { useForm, useFieldArray } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { AppButton, AppInput } from '@/shared/components/common'
import { inviteUsersSchema, type InviteUsersFormValues } from './invite.types'

const { handleSubmit, errors, control } = useForm<InviteUsersFormValues>({
  validationSchema: toTypedSchema(inviteUsersSchema),
  initialValues: { users: [{ email: '', name: '' }] },
})

// useFieldArray requires the form's control handle
const { fields, append, remove } = useFieldArray('users')

function addUser() {
  append({ email: '', name: '' })
}

const onSubmit = handleSubmit((values) => { /* ... */ })
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <h2 class="text-xl font-semibold">Invite Users</h2>

    <!-- ✅ Always use field.key (stable ID from VeeValidate) as the :key -->
    <div
      v-for="(field, index) in fields"
      :key="field.key"
      class="grid grid-cols-[1fr_1fr_auto] gap-3"
    >
      <div class="form-item">
        <AppInput
          :name="`users[${index}].email`"
          v-model="fields[index].value.email"
          placeholder="Email"
        />
        <span class="form-error">{{ errors[`users[${index}].email`] }}</span>
      </div>

      <div class="form-item">
        <AppInput
          :name="`users[${index}].name`"
          v-model="fields[index].value.name"
          placeholder="Name"
        />
        <span class="form-error">{{ errors[`users[${index}].name`] }}</span>
      </div>

      <AppButton
        v-if="fields.length > 1"
        type="button"
        @click="remove(index)"
        variant="danger"
      >
        Remove
      </AppButton>
    </div>

    <!-- Array-level error (e.g. "Add at least one user") -->
    <span v-if="errors.users" class="form-error">{{ errors.users }}</span>

    <AppButton type="button" variant="secondary" @click="addUser">+ Add User</AppButton>

    <hr />

    <div class="flex justify-end gap-3">
      <AppButton type="submit">Invite Users</AppButton>
    </div>
  </form>
</template>
```

**Rules:**
- Always use `field.key` as the `:key` in `v-for` — **never** use the loop `index` (violates AP-05 and causes input state bugs when rows are removed)
- Validate array-level constraints (min length, etc.) in the Zod schema via `.min()` on `z.array()`
- Array-level errors are accessible at `errors.fieldArrayName` (e.g. `errors.users`)
- Call `remove(index)` from `useFieldArray` — never splice the array manually

---

### RULE-FORM-09 · Submission Errors (Server-Side Errors)

After a failed mutation, map server error responses back to the form. Two categories of errors exist and each has a distinct UX response:

| Error type | What it is | How to display it |
|---|---|---|
| **Field-specific** | Server rejects a specific value (e.g. "Email already taken") | `setErrors({ fieldName: 'message' })` — appears inline under the field |
| **General** | Server failure unrelated to a specific field (network error, 500, etc.) | `toast.error(...)` — non-blocking notification |

```vue
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { useMutation } from '@tanstack/vue-query'
import { ApiError } from '@/shared/lib/apiClient'
import { AppButton, AppInput } from '@/shared/components/common'
import { signUpSchema, type SignUpFormValues } from './auth.types'

const { defineField, handleSubmit, errors, setErrors } = useForm<SignUpFormValues>({
  validationSchema: toTypedSchema(signUpSchema),
  initialValues: { email: '', name: '' },
})

const [email, emailProps] = defineField('email')
const [name, nameProps]   = defineField('name')

const signUpMutation = useMutation(api.auth.signUp())

const onSubmit = handleSubmit((values) => {
  signUpMutation.mutate(values, {
    onSuccess: () => {
      toast.success('Account created!')
    },
    onError: (error) => {
      if (error instanceof ApiError && error.status === 422) {
        // Field-specific errors from the API response body
        // Expected shape: { errors: { email: 'Already taken', name: '...' } }
        const fieldErrors = (error.body as { errors?: Record<string, string> })?.errors
        if (fieldErrors) {
          setErrors(fieldErrors)   // maps server errors to VeeValidate fields
          return
        }
      }
      // General errors: unrecognised status codes or network failures
      toast.error(error instanceof Error ? error.message : 'Something went wrong')
    },
  })
})
</script>

<template>
  <form @submit.prevent="onSubmit" class="space-y-4">
    <LoadingOverlay :is-loading="signUpMutation.isPending">
      <div class="grid gap-4">
        <div class="form-item">
          <label>Email</label>
          <AppInput v-model="email" v-bind="emailProps" />
          <span class="form-error">{{ errors.email }}</span>
        </div>
        <div class="form-item">
          <label>Name</label>
          <AppInput v-model="name" v-bind="nameProps" />
          <span class="form-error">{{ errors.name }}</span>
        </div>
        <AppButton type="submit" :disabled="signUpMutation.isPending" class="w-full">
          Sign up
        </AppButton>
      </div>
    </LoadingOverlay>
  </form>
</template>
```

**Rules:**
- Always check `error instanceof ApiError` before accessing `error.status` or `error.body`
- `setErrors` keys must match the VeeValidate field names exactly
- After `setErrors`, always `return` — do not also show a toast for the same error
- General errors (non-field-specific) must always surface via toast — never swallowed silently

---

### RULE-FORM-10 · Large Forms — Split with `useFormContext`

Forms with more than 6–8 fields must be split into sub-section components. Each section accesses the shared form state via `useFormContext`.

```
ParentForm.vue
  ├── ProfileSection.vue    ← useFormContext<ProfileFormValues>()
  ├── WorkHistorySection.vue← useFormContext<ProfileFormValues>() + useFieldArray
  └── NotificationsSection.vue ← useFormContext<ProfileFormValues>()
```

```ts
// profile.types.ts
import { z } from 'zod'

export const profileSchema = z.object({
  isPublic:     z.boolean(),
  name:         z.string().min(2, 'At least 2 characters'),
  bio:          z.string().optional(),
  gender:       z.enum(['male', 'female', 'other', '']),
  enableNotify: z.boolean(),
  notifyType:   z.enum(['all', 'mentions', '']),
  works: z.array(z.object({
    position: z.string().min(1, 'Required'),
    company:  z.string().min(1, 'Required'),
  })),
})

export type ProfileFormValues = z.infer<typeof profileSchema>
```

```vue
<!-- features/profile/ProfileForm.vue — parent owns useForm -->
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { profileSchema, type ProfileFormValues } from './profile.types'
import ProfileSection from './ProfileSection.vue'
import WorkHistorySection from './WorkHistorySection.vue'
import NotificationsSection from './NotificationsSection.vue'

const { handleSubmit } = useForm<ProfileFormValues>({
  validationSchema: toTypedSchema(profileSchema),
  initialValues: {
    isPublic: false, name: '', bio: '', gender: '',
    enableNotify: false, notifyType: '', works: [],
  },
})

const onSubmit = handleSubmit((values) => { /* submit */ })
</script>

<template>
  <form @submit.prevent="onSubmit" class="divide-y">
    <ProfileSection />
    <WorkHistorySection />
    <NotificationsSection />
    <div class="py-6">
      <button type="submit">Save Profile</button>
    </div>
  </form>
</template>
```

```vue
<!-- features/profile/ProfileSection.vue — child uses useFormContext -->
<script setup lang="ts">
import { useFormContext } from 'vee-validate'
import { AppInput, AppSelect, AppTextarea } from '@/shared/components/common'
import type { ProfileFormValues } from './profile.types'

// ✅ useFormContext — access the parent form without prop drilling
const { defineField, errors } = useFormContext<ProfileFormValues>()

const [name, nameProps]   = defineField('name')
const [bio, bioProps]     = defineField('bio')
const [gender, genderProps] = defineField('gender')
</script>

<template>
  <div class="space-y-4 py-6">
    <h2 class="section-title">Profile</h2>

    <div class="form-item">
      <label>Name</label>
      <AppInput v-model="name" v-bind="nameProps" />
      <span class="form-error">{{ errors.name }}</span>
    </div>

    <div class="form-item">
      <label>Bio</label>
      <AppTextarea v-model="bio" v-bind="bioProps" />
      <span class="form-error">{{ errors.bio }}</span>
    </div>

    <div class="form-item">
      <label>Gender</label>
      <AppSelect v-model="gender" v-bind="genderProps">
        <option value="">Select…</option>
        <option value="male">Male</option>
        <option value="female">Female</option>
        <option value="other">Other</option>
      </AppSelect>
      <span class="form-error">{{ errors.gender }}</span>
    </div>
  </div>
</template>
```

```vue
<!-- features/profile/WorkHistorySection.vue — child with field array -->
<script setup lang="ts">
import { useFormContext, useFieldArray } from 'vee-validate'
import { AppButton, AppInput } from '@/shared/components/common'
import type { ProfileFormValues } from './profile.types'

const { errors } = useFormContext<ProfileFormValues>()

const { fields, append, remove } = useFieldArray<ProfileFormValues>('works')

function addWork() {
  append({ position: '', company: '' })
}
</script>

<template>
  <div class="space-y-4 py-6">
    <h2 class="section-title">Work History</h2>

    <div
      v-for="(field, index) in fields"
      :key="field.key"
      class="border rounded p-4 grid grid-cols-2 gap-3"
    >
      <div class="form-item">
        <label>Position</label>
        <AppInput v-model="fields[index].value.position" :name="`works[${index}].position`" />
        <span class="form-error">{{ errors[`works[${index}].position`] }}</span>
      </div>
      <div class="form-item">
        <label>Company</label>
        <AppInput v-model="fields[index].value.company" :name="`works[${index}].company`" />
        <span class="form-error">{{ errors[`works[${index}].company`] }}</span>
      </div>
      <div class="col-span-2 flex justify-end">
        <AppButton type="button" @click="remove(index)" variant="danger">Delete</AppButton>
      </div>
    </div>

    <AppButton type="button" variant="secondary" @click="addWork">+ Add Work</AppButton>
  </div>
</template>
```

**Rules:**
- Only the **parent component** calls `useForm` — child sections call `useFormContext`
- `useFormContext` must be typed with the same generic as the parent `useForm<T>`
- Never pass the form instance as a prop — `useFormContext` handles this automatically via Vue's provide/inject
- The submit button lives in the parent — child sections render fields only
- Each section component follows RULE-COMP-06 (300-line limit) independently

---

### RULE-FORM-11 · Form Validation Mode

By default VeeValidate validates on submit. Adjust the mode for better UX based on context.

```ts
// ✅ Recommended defaults per use case

// Standard form — validate on submit, then re-validate on change after first submit
const { defineField, handleSubmit, errors } = useForm({
  validationSchema: toTypedSchema(schema),
  validateOnMount: false,   // don't show errors before user interacts
})

// Edit form (pre-populated data) — validate eagerly so user sees state immediately
const { defineField, handleSubmit, errors } = useForm({
  validationSchema: toTypedSchema(schema),
  initialValues: existingData,
  validateOnMount: true,
})
```

For per-field validation mode, pass options to `defineField`:

```ts
// Validate this field on blur (default) — least intrusive
const [email, emailProps] = defineField('email', {
  validateOnBlur: true,
  validateOnChange: false,
  validateOnInput: false,
})

// Validate on every keystroke — use only for real-time feedback (e.g. password strength)
const [password, passwordProps] = defineField('password', {
  validateOnInput: true,
})
```

**Rules:**
- `validateOnMount: false` is the default for new forms — avoid showing errors before the user has typed anything
- Edit forms with pre-populated data should use `validateOnMount: true`
- Real-time validation (on input) is reserved for fields where immediate feedback genuinely helps the user (e.g. password strength indicator)

---

# APPENDIX — Architecture Mental Model

```
User Interaction
      |
  Component              <- render UI, fire events, handle loading/error display
      |
  Composable (useXxx)    <- reactive logic, wraps TanStack Query or manual state
      |
  Service / API Module   <- pure async HTTP functions, queryOptions/mutationOptions
      |
  Backend API

  ─────────────────────────────────────────────────────────────
  State classification:

  Server state            -> TanStack Query  (cache, sync, background updates)
  URL-appropriate state   -> vue-router      (search, filters, pagination)
  Shared UI state         -> Pinia           (auth session, theme, layout prefs)
  Local UI state          -> ref() in comp   (modal open/closed, tab index)
  Form state              -> VeeValidate     (values, errors, submission state)
  ─────────────────────────────────────────────────────────────
```

```
TanStack Query loading states:
  isLoading          -> first fetch, no cache  -> full skeleton / spinner
  isFetching         -> background refetch     -> NProgress bar, keep content
  mutation.isPending -> mutation running        -> disable button / LoadingOverlay
```

```
Form state flow:
  Zod schema + toTypedSchema()
      ↓
  useForm / useFormContext
      ↓
  defineField → v-model + v-bind on inputs
      ↓
  handleSubmit → runs Zod validation first
      ↓
  useMutation.mutate()
      ↓
  onError → setErrors (field errors) | toast (general errors)
```

```
Reactivity budget:
  ref<T>       -> simple values, objects replaced wholesale
  computed     -> derived values (read-only, cached)
  shallowRef   -> large/external objects (chart, editor instances)
  reactive     -> avoid unless deep object reactivity is explicitly needed
```
