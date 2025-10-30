<script lang="ts">
	const props = $props();

	console.log(props.test);

	// Type 'string' is not assignable to type 'number'.ts(2322)
	const str: number = 'string';
	console.log(str);
</script>
