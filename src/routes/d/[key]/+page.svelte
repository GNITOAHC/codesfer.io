<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Badge } from '$lib/components/ui/badge';
	import * as Card from '$lib/components/ui/card';
	import { Terminal as TerminalIcon, Download, Lock } from '@lucide/svelte';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { canDownloadAnonymously, objectDownloadUrl } from '$lib/api';

	let { data } = $props();

	const title = $derived(data.info?.path ?? 'Protected file');
	const description = $derived(
		data.info
			? `Shared by ${data.info.owner} via Codesfer`
			: data.gate === 'auth'
				? '🔒 Sign-in required · Shared via Codesfer'
				: '🔒 Password protected · Shared via Codesfer'
	);
	// Same fields `codesfer inspect` prints (internal/cli/inspect.go).
	const desc = $derived(
		typeof data.info?.metadata?.desc === 'string' ? data.info.metadata.desc.trim() : ''
	);
	const treeLines = $derived(renderTree(data.info?.metadata?.tree));
	const downloadUrl = $derived(
		data.info ? objectDownloadUrl(data.info, data.key, data.password) : ''
	);
	// This page redirects CLI user-agents straight to the archive (see
	// +page.server.ts), so the share link doubles as a curl target — but only
	// when the object needs no session, since curl carries none.
	const curlable = $derived(data.info != null && canDownloadAnonymously(data.info, data.password));
	const curlCommand = $derived(
		`curl -OJL ${page.url.origin}/d/${data.key}` +
			(data.password ? `?password=${encodeURIComponent(data.password)}` : '')
	);

	function formatDate(unixSeconds: number): string {
		return new Date(unixSeconds * 1000).toLocaleString();
	}

	// Mirrors the CLI's printTree: flat "a/b/c" paths → sorted ├──/└── lines,
	// directories suffixed with "/".
	function renderTree(raw: unknown): string[] {
		if (!Array.isArray(raw)) return [];
		type Node = Map<string, Node>;
		const root: Node = new Map();
		for (const p of raw) {
			if (typeof p !== 'string') continue;
			let cur = root;
			for (const part of p.split('/').filter(Boolean)) {
				if (!cur.has(part)) cur.set(part, new Map());
				cur = cur.get(part)!;
			}
		}
		const lines: string[] = [];
		const walk = (node: Node, prefix: string) => {
			const names = [...node.keys()].sort();
			names.forEach((name, i) => {
				const last = i === names.length - 1;
				const child = node.get(name)!;
				lines.push(prefix + (last ? '└── ' : '├── ') + name + (child.size ? '/' : ''));
				walk(child, prefix + (last ? '    ' : '│   '));
			});
		};
		walk(root, '');
		return lines;
	}
</script>

<svelte:head>
	<title>{title} - Codesfer</title>
	<!-- Share links leak the filename in the og: tags below, so they must never
	     be indexed. Deliberately NOT disallowed in robots.txt: a disallowed URL
	     is never fetched, so this tag would never be read. -->
	<meta name="robots" content="noindex, nofollow" />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<!-- og:type is set site-wide in src/app.html with this same value; a second
	     identical tag here was redundant. The filename-based title and
	     description above are the share unfurl and stay untouched. -->
</svelte:head>

<div class="flex min-h-screen flex-col">
	<header class="border-b border-border">
		<div class="container mx-auto flex h-14 items-center px-4">
			<a href={resolve('/')} class="flex items-center gap-2 font-semibold">
				<TerminalIcon class="h-5 w-5 text-primary" />
				<span>Codesfer</span>
			</a>
		</div>
	</header>

	<main class="container mx-auto flex flex-1 items-center justify-center px-4 py-16">
		<Card.Root class="w-full max-w-md">
			{#if data.info}
				<Card.Header>
					<Card.Title class="flex items-center gap-2">
						{data.info.path}
						{#if data.info.protected}
							<Badge variant="secondary">protected</Badge>
						{/if}
						{#if data.info.access_scope !== 'public'}
							<Badge variant="secondary">
								{data.info.access_scope === 'owner' ? 'private' : 'sign-in required'}
							</Badge>
						{/if}
					</Card.Title>
					<Card.Description>
						Shared by {data.info.owner} · {formatDate(data.info.created_at)}
						{#if data.info.expires_at}
							<br />Expires {formatDate(data.info.expires_at)}
						{/if}
					</Card.Description>
				</Card.Header>
				<Card.Content class="flex flex-col gap-4">
					{#if desc}
						<p class="text-sm wrap-break-word whitespace-pre-line">{desc}</p>
					{/if}
					{#if treeLines.length > 0}
						<pre
							class="max-h-60 overflow-auto rounded-md border border-border px-3 py-2 font-mono text-xs leading-relaxed text-muted-foreground">{treeLines.join(
								'\n'
							)}</pre>
					{/if}
					<Button href={downloadUrl} class="gap-2">
						<Download class="h-4 w-4" />
						Download
					</Button>
					{#if curlable}
						<p class="text-xs text-muted-foreground">
							Or from your terminal:
							<code
								class="mt-1 block overflow-x-auto rounded-md border border-border px-2 py-1.5 font-mono"
								>{curlCommand}</code
							>
						</p>
					{/if}
				</Card.Content>
			{:else if data.gate === 'auth'}
				<Card.Header>
					<Card.Title class="flex items-center gap-2">
						<Lock class="h-4 w-4" />
						Sign-in required
					</Card.Title>
					<Card.Description>
						Sign in to your Codesfer account to download this file.
					</Card.Description>
				</Card.Header>
				<Card.Content>
					<Button
						href={`${resolve('/dashboard')}?redirect=${encodeURIComponent(`/d/${data.key}`)}`}
						class="w-full">Sign in</Button
					>
				</Card.Content>
			{:else}
				<Card.Header>
					<Card.Title class="flex items-center gap-2">
						<Lock class="h-4 w-4" />
						Protected file
					</Card.Title>
					<Card.Description>This file requires a password to download.</Card.Description>
				</Card.Header>
				<Card.Content>
					<form method="GET" class="flex flex-col gap-4">
						<label class="flex flex-col gap-1.5 text-sm">
							Password
							<input
								type="password"
								name="password"
								required
								class="h-9 rounded-md border border-input bg-transparent px-3 text-sm outline-none focus-visible:ring-2 focus-visible:ring-ring"
							/>
						</label>
						{#if data.wrongPassword}
							<p class="text-sm text-destructive">Wrong password, try again.</p>
						{/if}
						<Button type="submit">Unlock</Button>
					</form>
				</Card.Content>
			{/if}
		</Card.Root>
	</main>
</div>
