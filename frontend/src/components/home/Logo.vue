<script setup lang="ts">
import { computed } from 'vue'
import { useColorScheme } from '@/composables/useColorScheme'

const props = withDefaults(defineProps<{
	fullName?: boolean
}>(), {
	fullName: false,
})

const { isDark } = useColorScheme()

const CustomLogo = computed(() => {
	const lightLogo = window.CUSTOM_LOGO_URL
	const darkLogo = window.CUSTOM_LOGO_URL_DARK

	if (!lightLogo && !darkLogo) return ''
	if (!darkLogo) return lightLogo
	if (!lightLogo) return darkLogo

	return isDark.value ? darkLogo : lightLogo
})
</script>

<template>
	<div>
		<div
			v-if="!CustomLogo"
			:aria-label="props.fullName ? 'Project Management Planning' : 'PMP'"
			class="brand-logo"
			:class="[{ 'is-full-name': props.fullName }]"
			role="img"
		>
			<span
				class="brand-mark"
				aria-hidden="true"
			>P</span>
			<span class="brand-name">{{ props.fullName ? 'Project Management Planning' : 'PMP' }}</span>
		</div>
		<img
			v-else
			:src="CustomLogo"
			:alt="props.fullName ? 'Project Management Planning' : 'PMP'"
			class="logo"
		>
	</div>
</template>

<style lang="scss" scoped>
.brand-logo {
	display: inline-flex;
	align-items: center;
	gap: 0.65rem;
	color: #196aff;
	font-family: Quicksand, sans-serif;
	font-weight: 700;
	line-height: 1;
}

.brand-mark {
	display: inline-grid;
	inline-size: 2.5rem;
	block-size: 2.5rem;
	place-items: center;
	border-radius: 50%;
	background: #196aff;
	color: #fff;
	font-size: 1.7rem;
}

.brand-name {
	font-size: 1.55rem;
	white-space: nowrap;
}

.brand-logo.is-full-name .brand-name {
	font-size: 1.15rem;
}

.logo {
	color: var(--logo-text-color);
	max-inline-size: 168px;
	max-block-size: 48px;
}
</style>
