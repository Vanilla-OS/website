<template>
  <policy-document :policy="policy" related-route="cookies-policy" />
</template>

<script lang="ts">
import { defineComponent } from "vue";
import PolicyDocument from "@/components/PolicyDocument.vue";
import policy from "@/policies/privacy.json";

export default defineComponent({
  name: "privacy-policy",
  components: { PolicyDocument },
  data() {
    return { policy };
  },
});
</script>
