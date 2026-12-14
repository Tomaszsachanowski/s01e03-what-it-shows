<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import { groupByCause, uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  let { ticket }: { ticket: number } = $props();

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === ticket));
  const groups = $derived(groupByCause(merged, tenantOf));

  const tags = (taggedAs: Record<string, number>) =>
    Object.entries(taggedAs)
      .sort((a, b) => b[1] - a[1])
      .map(([tag, count]) => `${tag} ×${count}`)
      .join(' · ');
</script>

<p class="sum">
  <strong>{merged.length}</strong> unique reports in #{ticket} ·
  <strong>{groups.length}</strong> underlying problems
</p>

<table>
  <thead>
    <tr><th>problem</th><th>reports</th><th>intake tags</th><th>tenants</th><th>period</th></tr>
  </thead>
  <tbody>
    {#each groups as group (group.cause)}
      <tr>
        <td><code>{group.cause}</code></td>
        <td>{group.reports.length}</td>
        <td>{tags(group.taggedAs)}</td>
        <td>{group.tenants}</td>
        <td>{group.firstSeen} → {group.lastSeen}</td>
      </tr>
    {/each}
  </tbody>
</table>

<style>
  .sum { font-size: 1.1rem; }
  table { width: 100%; }
</style>
