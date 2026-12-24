<!-- src/routes/+page.svelte -->
<script>
  import PageBuilder from '$lib/components/PageBuilder.svelte';

  let { data } = $props();

  const siteUrl = 'https://interfeed.ru';


  const page = $derived(data.pageData?.page || {});
  const raw = $derived(page.raw || {});

  const title = $derived(
    raw.meta_title || page.title || 'ООО Интерфид — корма и кормовые добавки'
  );
  const description = $derived(
    raw.meta_description ||
      'Высококачественные корма и кормовые добавки для сельскохозяйственных животных от компании Интерфид: широкий ассортимент, оптовые продажи, доставка.'
  );
  const keywords = $derived(raw.meta_keywords || '');

  const ogTitle = $derived(raw.meta_title || 'ООО Интерфид — корма и кормовые добавки');
  const ogImage = `${siteUrl}/png/interfeed_logo_og.png`;
  const ogUrl = 'https://interfeed.ru/';
</script>

<svelte:head>
  <title>{title}</title>

  {#if description}
    <meta name="description" content={description} />
    <meta property="og:description" content={description} />
  {/if}

  {#if keywords}
    <meta name="keywords" content={keywords} />
  {/if}

  <meta property="og:title" content={ogTitle} />
  <meta property="og:type" content="website" />
  <meta property="og:url" content={ogUrl} />
  <meta property="og:image" content={ogImage} />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:image:alt" content="Логотип Интерфид" />
  <meta property="og:site_name" content="Интерфид" />
</svelte:head>

<PageBuilder data={data.pageData} />
