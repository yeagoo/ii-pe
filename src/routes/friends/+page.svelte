<script lang="ts">
	import { Link } from "lucide-svelte";
	import { m } from "$lib/paraglide/messages";
</script>

<div class="max-w-4xl w-full mx-auto px-6 md:px-8 py-10 md:py-16">
	<h1 class="text-4xl md:text-5xl text-center mb-10 flex items-center justify-center gap-3">
		<Link size="36" />
		{m["friends.title"]()}
	</h1>

	<div class="flex flex-col gap-6">
		<div class="friend-card">
			<div class="flex flex-wrap justify-center gap-4 friend-links">
				<a href="https://debian.club/" target="_blank" rel="noopener noreferrer">Debian.Club</a>
				<a href="https://hestiacp.cn/" target="_blank" rel="noopener noreferrer">HesitaCP CN</a>
				<a href="https://portcyou.com/" target="_blank" rel="noopener noreferrer">PortCyou</a>
				<a href="https://cloud.fan/" target="_blank" rel="noopener noreferrer">CloudFan</a>
				<a href="https://bigkr.com/" target="_blank" rel="noopener noreferrer">BigKr</a>
				<a href="https://www.almalinux.com.cn/" target="_blank" rel="noopener noreferrer">AlmaLinuxCN</a>
			</div>
		</div>

		<div class="friend-card">
			<div class="flex flex-wrap justify-center gap-4 friend-links">
				<a href="https://p.cafe/" target="_blank" rel="noopener noreferrer">P.Cafe</a>
				<a href="https://www.rank.fan/" target="_blank" rel="noopener noreferrer">RankFan</a>
				<a href="https://www.apponarm.com/" target="_blank" rel="noopener noreferrer">APP on ARM</a>
				<a href="https://freehost.work/" target="_blank" rel="noopener noreferrer">FreeHost</a>
				<a href="https://mf8.biz/" target="_blank" rel="noopener noreferrer">MF8</a>
				<a href="https://aat.ee/" target="_blank" rel="noopener noreferrer">AAT.ee</a>
				<a href="https://ii.pe/" target="_blank" rel="noopener noreferrer">II.Pe</a>
			</div>
		</div>

		<div class="friend-card">
			<div class="flex flex-wrap justify-center gap-4 friend-links">
				<a href="https://www.screenhello.com/" target="_blank" rel="noopener noreferrer">ScreenHello</a>
				<a href="https://eol.wiki/" target="_blank" rel="noopener noreferrer">EOL.Wiki</a>
				<a href="https://geo.fan/" target="_blank" rel="noopener noreferrer">GEO.Fan</a>
				<a href="https://hiemdash.com" target="_blank" rel="noopener noreferrer">HiEmdash</a>
				<a href="https://qoo.im" target="_blank" rel="noopener noreferrer">QOO.IM</a>
				<a href="https://web.casa/" target="_blank" rel="noopener noreferrer">WebCasa</a>
				<a href="https://litehttpd.com/" target="_blank" rel="noopener noreferrer">LiteHTTPD</a>
				<a href="https://llstack.com/" target="_blank" rel="noopener noreferrer">LLStack</a>
			</div>
		</div>
	</div>

	<div class="flex flex-wrap justify-center gap-4 mt-10 items-center">
		<a href="https://hicyou.com/" target="_blank" rel="noopener noreferrer">
			<img src="https://hicyou.com/badge/featured-light.svg" alt="Featured on Hicyou" class="h-8 dark:hidden" />
			<img src="https://hicyou.com/badge/featured-dark.svg" alt="Featured on Hicyou" class="h-8 hidden dark:block" />
		</a>
		<a href="https://www.aat.ee/" target="_blank" rel="noopener noreferrer">
			<img src="https://www.aat.ee/images/badges/top1-light.svg" alt="Featured on AAT" class="h-8 dark:hidden" />
			<img src="https://www.aat.ee/images/badges/top1-dark.svg" alt="Featured on AAT" class="h-8 hidden dark:block" />
		</a>
		<a href="https://www.mf8.biz/" target="_blank" rel="noopener noreferrer">
			<img src="https://www.mf8.biz/badge/badge_light.svg" alt="Featured on MF8" class="h-8 dark:hidden" />
			<img src="https://www.mf8.biz/badge/badge_dark.svg" alt="Featured on MF8" class="h-8 hidden dark:block" />
		</a>
		<a href="https://bigkr.com/" target="_blank" rel="noopener noreferrer">
			<img src="https://bigkr.com/badge/badge_light.svg" alt="Featured on BigKr" class="h-8 dark:hidden" />
			<img src="https://bigkr.com/badge/badge_dark.svg" alt="Featured on BigKr" class="h-8 hidden dark:block" />
		</a>
	</div>
</div>

<style lang="postcss">
	.friend-card {
		@apply bg-panel rounded-2xl p-6 shadow-panel;
	}

	.friend-links a {
		@apply text-muted hover:text-foreground transition-colors text-lg;
	}
</style>
