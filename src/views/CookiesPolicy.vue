<template>
  <policy-document :policy="policy" related-route="privacy-policy" />
</template>

<script lang="ts">
import { defineComponent } from "vue";
import PolicyDocument from "@/components/PolicyDocument.vue";
import policy from "@/policies/cookies.json";

export default defineComponent({
  name: "cookies-policy",
  components: { PolicyDocument },
  data() {
    return { policy };
  },
});
</script>
