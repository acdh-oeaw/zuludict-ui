<script setup lang="ts">
import type { DictQueryParams } from "@/types/global.ts";

const t = useTranslations();
const store = useDictStore();

await store.initialize();

const hasDict = store.dicts.value.length > 0;

const params = reactive<DictQueryParams>({
	isQueryVisible: true,
	isTextInputManual: false,
	textId: store.dicts.value[0]?.id ?? "",
});

const lastQueryParam = ref<string | null>(null);
const onQueryParam = (queryString: string) => {
	lastQueryParam.value = queryString;
};

usePageMetadata({
	description: t("IndexPage.description"),
	title: t("IndexPage.meta.title"),
});
</script>

<template>
	<MainContent class="container grid content-start gap-y-8 py-8">
		<PageTitle>{{ t("IndexPage.title") }}</PageTitle>
		<p class="max-w-prose text-gray-700">{{ t("IndexPage.description") }}</p>

		<Suspense v-if="hasDict">
			<template #default>
				<DictQueryWindowContent :params="params" @update-query-param="onQueryParam" />
			</template>
			<template #fallback>
				<div class="relative min-h-[400px]">
					<Centered>
						<LoadingIndicator />
					</Centered>
				</div>
			</template>
		</Suspense>

		<div v-else class="rounded-md border border-red-300 bg-red-50 p-4 text-red-800">
			{{ t("IndexPage.error") }}
		</div>
	</MainContent>
</template>
