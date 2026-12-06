<script lang="ts">
	import Icon from '#lib/components/Icon.svelte';
	import { goto } from '$app/navigation';
	import {
		mdiPageFirst,
		mdiChevronLeft,
		mdiChevronRight,
		mdiPageLast,
		mdiPlay,
	} from '@mdi/js';

	let { currentPage = 1, totalPage = 0, createLink = (_n: number) => {} } = $props();
	let customPage = $derived(currentPage);

	let dialog: HTMLDialogElement;

	export function showModal() {
		dialog.showModal();
	}
</script>

<dialog class="modal modal-bottom" bind:this={dialog}>
	<div class="modal-box mx-auto w-full max-w-160">
		<h3 class="text-lg font-bold">Move to page</h3>
		<div class="flex flex-col py-4">
			<label class="input">
				<input type="number" class="input join" bind:value={customPage} min="1" max={totalPage} />
				<span class="label flex-1">/ {totalPage}</span>
				<button class="" onclick={() => goto(createLink(customPage))}>
					<Icon path={mdiPlay} />
				</button>
			</label>
			<div class="join mt-3 grid	 grid-cols-4">
				<button class="btn join-item flex-none" onclick={() => goto(createLink(1))}>
					<Icon path={mdiPageFirst} />
					<div class="text hidden sm:block">First</div></button
				>
				<button
					class="btn join-item flex-none"
					class:btn-disabled={currentPage <= 1}
					onclick={() => goto(createLink(Math.max(currentPage - 1, 1)))}
				>
					<Icon path={mdiChevronLeft} />
					<div class="text hidden sm:block">Previous</div>
				</button>

				<button
					class="btn join-item flex-none"
					class:btn-disabled={currentPage >= totalPage}
					onclick={() => goto(createLink(Math.min(currentPage + 1, totalPage)))}
				>
					<Icon path={mdiChevronRight} />
					<div class="text hidden sm:block">Next</div>
				</button>
				<button class="btn join-item" onclick={() => goto(createLink(totalPage))}>
					<Icon path={mdiPageLast} />
					<div class="text hidden sm:block">Last</div>
				</button>
			</div>
		</div>
	</div>
	<form method="dialog" class="modal-backdrop">
		<button>close</button>
	</form>
</dialog>
