<script lang="ts">
	import { m } from "$lib/paraglide/messages";

	const year = new Date().getFullYear();
</script>


<footer
	class="hidden md:block w-full h-24 border-t border-separator fixed bottom-0 mt-12"
>
	<div
		class="w-full h-full flex flex-col items-center justify-center text-muted gap-2 relative"
	>
		<div class="flex items-center gap-3">
			<p>{m["footer.copyright"]({ year })}</p>
			<p>•</p>
			<a
				class="hover:underline font-normal"
				href="/privacy/"
			>
				{m["footer.privacy_policy"]()}
			</a>
		</div>
		<div class="flex flex-wrap items-center justify-center gap-3">
			<a href="https://hicyou.com/" target="_blank" rel="noopener noreferrer">
				<img src="https://hicyou.com/badge/featured-light.svg" alt="Featured on Hicyou" class="h-5 dark:hidden" />
				<img src="https://hicyou.com/badge/featured-dark.svg" alt="Featured on Hicyou" class="h-5 hidden dark:block" />
			</a>
			<a href="https://www.aat.ee/" target="_blank" rel="noopener noreferrer">
				<img src="https://www.aat.ee/images/badges/top1-light.svg" alt="Featured on AAT" class="h-5 dark:hidden" />
				<img src="https://www.aat.ee/images/badges/top1-dark.svg" alt="Featured on AAT" class="h-5 hidden dark:block" />
			</a>
			<a href="https://www.mf8.biz/" target="_blank" rel="noopener noreferrer">
				<img src="https://www.mf8.biz/badge/badge_light.svg" alt="已收录于 米饭粑" class="h-5 dark:hidden" />
				<img src="https://www.mf8.biz/badge/badge_dark.svg" alt="已收录于 米饭粑" class="h-5 hidden dark:block" />
			</a>
			<a href="https://bigkr.com/" target="_blank" rel="noopener noreferrer">
				<img src="https://bigkr.com/badge/badge_light.svg" alt="Featured on BigKr" class="h-5 dark:hidden" />
				<img src="https://bigkr.com/badge/badge_dark.svg" alt="Featured on BigKr" class="h-5 hidden dark:block" />
			</a>
		</div>
	</div>

	<div
		class="absolute bottom-0 left-0 w-full h-24 -z-10 pointer-events-none"
		style="background: linear-gradient(to bottom, transparent, var(--bg) 100%)"
	></div>
</footer>
