# alpinejs-notification-components-for-laravel-applications
alpinejs notification components for laravel applications

```
@session('success')
    <div x-data="{
        show: true,
        duration: 3000,
        timer: null,
        init() {
            this.timer = setTimeout(() => this.dismiss(), this.duration)
        },
        dismiss() {
            clearTimeout(this.timer)
            this.show = false
        }
    }"
    x-show="show"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0 translate-x-full"
    x-transition:enter-end="opacity-100 translate-x-0"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100 translate-x-0"
    x-transition:leave-end="opacity-0 translate-x-full"
    @keydown.escape.window="dismiss()"
    role="alert"
    aria-live="assertive"
    class="fixed bottom-4 right-4 z-50">

        <div class="bg-primary px-4 py-3 rounded-lg shadow-lg">
            <div class="flex justify-between items-center gap-4">
                <p class="text-sm font-medium">
                    {{ $value }}
                </p>
                <button @click="dismiss()" aria-label="Close message"
                    class="text-gray-400 hover:text-gray-600 dark:text-gray-800 dark:hover:text-gray-300 shrink-0">
                    &times;
                </button>
            </div>
        </div>
    </div>
@endsession
```

```
@if (session()->has('message'))
    <div
        x-data="{ show: true }"
        x-init="setTimeout(() => show = false, 5000)"
        x-show="show"
        x-transition:enter="transition transform ease-out duration-300"
        x-transition:enter-start="translate-x-full opacity-0"
        x-transition:enter-end="translate-x-0 opacity-100"
        x-transition:leave="transition transform ease-in duration-300"
        x-transition:leave-start="translate-x-0 opacity-100"
        x-transition:leave-end="translate-x-full opacity-0"
        class="fixed top-4 right-4 z-50 w-[90%] max-w-md px-4"
    >
        <div class="border-l-8 border-green-500 bg-white text-gray-800 dark:bg-gray-600 dark:text-white shadow-lg rounded-md px-6 py-4">
            <div class="flex justify-between items-center">
                <p class="text-sm font-medium">
                    {{ session('message') }}
                </p>
                <button @click="show = false"
                    class="text-gray-400 hover:text-gray-600 dark:text-gray-800 dark:hover:text-gray-300 ml-4">
                    &times;
                </button>
            </div>
        </div>
    </div>
@endif
```

```
<div
    x-data="{ show: true }"
    x-init="setTimeout(() => show = false, 3000)"
    x-show="show"
    x-transition.opacity.duration.300ms
    class="bg-primary px-4 py-3 absolute bottom-4 right-4 rounded-lg"
>
    {{ $value }}
</div>
```
