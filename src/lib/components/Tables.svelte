<script lang="ts">
	import { getContext } from 'svelte';
	const i18n = getContext('i18n');
</script>

<div class="w-full h-full flex flex-col gap-4 p-4">
	<div class="flex items-center justify-between">
		<h1 class="text-xl font-semibold text-base-900 dark:text-base-100">{$i18n.t('Tables')}</h1>
		<button
			class="px-3 py-1.5 text-sm rounded-lg bg-base-100 dark:bg-base-900 text-base-900 dark:text-base-100 hover:bg-base-200 dark:hover:bg-base-800 transition"
			type="button"
		>
			{$i18n.t('New Table')}
		</button>
	</div>
	<div class="flex-1 min-h-0 rounded-lg border border-base-100 dark:border-base-850 bg-base-50 dark:bg-base-950 p-6 flex items-center justify-center text-sm text-base-500 dark:text-base-400">
		{$i18n.t('No tables yet. Create one to get started.')}
	</div>
</div>