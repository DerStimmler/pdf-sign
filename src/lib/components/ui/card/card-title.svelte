<script lang="ts">
	import type { HTMLAttributes } from "svelte/elements";
	import type { HeadingLevel } from "./index.ts";
	import { cn, type WithElementRef } from "#lib/utils.ts";

	let {
		ref = $bindable(null),
		class: className,
		tag = "h3",
		children,
		...restProps
	}: WithElementRef<HTMLAttributes<HTMLHeadingElement>> & { tag?: HeadingLevel } = $props();
</script>

<svelte:element
	this={tag}
	bind:this={ref}
	data-slot="card-title"
	class={cn(
		"text-lg font-semibold leading-none tracking-tight",
		className
	)}
	{...restProps}
>
	{@render children?.()}
</svelte:element>
