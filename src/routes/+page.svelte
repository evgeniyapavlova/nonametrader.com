<script>
	import AllBlocks from '$comps/AllBlocks.svelte';
	import meta_img from '$lib/images/meta__img__en.jpg';

	const title = 'นิรนาม เทรดเดอร์';
	const desc = 'ที่นี่ เทรดเดอร์ไม่ได้แค่เทรด — แต่ยกระดับวิธีคิดกลยุทธ์และผลลัพธ์ทางการเงินของคุณ';
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={desc} />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={desc} />
	<meta property="og:image" content={meta_img} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={desc} />
	<meta name="twitter:image" content={meta_img} />
</svelte:head>

<AllBlocks />
