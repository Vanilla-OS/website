<template>
  <div class="flexList anim--fadeIn">
    <div class="text text--rich text--sm policy">
      <p>{{ policy.lastUpdatedLabel }}: {{ policy.lastUpdated }}</p>
      <p>
        {{ policy.relatedDocument.prefix }}
        <router-link :to="{ name: relatedRoute }">{{
          policy.relatedDocument.label
        }}</router-link>
      </p>
      <template v-for="section in policy.sections" :key="section.id">
        <h2>{{ section.title }}</h2>
        <p
          v-for="paragraph in section.paragraphs"
          :key="paragraph"
          class="policy-paragraph"
        >
          {{ paragraph }}
        </p>
        <ul v-if="section.list">
          <li v-for="entry in section.list" :key="entry">{{ entry }}</li>
        </ul>
        <ul v-if="section.items">
          <li v-for="item in section.items" :key="item.title">
            <b>{{ item.title }}</b
            >: {{ item.description }}
            <template v-for="link in item.links" :key="link.href">
              <a :href="link.href" rel="noopener" target="_blank">{{
                link.label
              }}</a
              >{{ " " }}
            </template>
          </li>
        </ul>
        <template v-for="table in section.tables" :key="table.title">
          <h3>{{ table.title }}</h3>
          <div class="table">
            <table class="table-content">
              <thead>
                <tr>
                  <th v-for="column in table.columns" :key="column">
                    {{ column }}
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="row in table.rows"
                  :key="row.join()"
                  class="table-row"
                >
                  <td v-for="(cell, index) in row" :key="index">{{ cell }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </template>
      </template>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import type { PropType } from "vue";

export interface Policy {
  lastUpdatedLabel: string;
  lastUpdated: string;
  relatedDocument: { prefix: string; label: string };
  sections: {
    id: string;
    title: string;
    paragraphs?: string[];
    list?: string[];
    items?: {
      title: string;
      description: string;
      links?: { label: string; href: string }[];
    }[];
    tables?: { title: string; columns: string[]; rows: string[][] }[];
  }[];
}

export default defineComponent({
  name: "policy-document",
  props: {
    policy: {
      type: Object as PropType<Policy>,
      required: true,
    },
    relatedRoute: {
      type: String,
      required: true,
    },
  },
});
</script>

<style scoped>
.policy {
  min-width: 0;
  max-width: 100%;
}

h2,
h3 {
  margin: 30px 0 10px;
}

.policy-paragraph {
  margin-bottom: 10px;
  white-space: pre-line;
}
</style>
