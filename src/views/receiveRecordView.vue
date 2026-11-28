<script setup lang="ts">
import { onMounted, ref } from 'vue';
import Card from 'primevue/card';
import Paginator from 'primevue/paginator';
import Tag from 'primevue/tag';
import { useToast } from 'primevue/usetoast';
import { request } from '@/lib/api';
import { fmtDate, formatYuan } from '@/lib/format';
import type { Paged, PhoneOccupationRecord } from '@/types';

const toast = useToast();
const items = ref<PhoneOccupationRecord[]>([]);
const loading = ref(true);
const page = ref(1);
const pageSize = 50;
const total = ref(0);

async function load(): Promise<void> {
  loading.value = true;
  try {
    const query = new URLSearchParams({
      page: String(page.value),
      page_size: String(pageSize),
    });
    const data = await request<Paged<PhoneOccupationRecord>>(`/sms/occupations?${query.toString()}`);
    items.value = data.items;
    total.value = data.total;
    const maxPage = Math.max(1, Math.ceil(data.total / pageSize));
    if (page.value > maxPage) {
      page.value = maxPage;
      await load();
      return;
    }
  } catch (error) {
    toast.add({ severity: 'error', summary: '加载失败', detail: error instanceof Error ? error.message : '请稍后重试', life: 3000 });
  } finally {
    loading.value = false;
  }
}

function onPage(event: { page: number }): void {
  page.value = event.page + 1;
  void load();
}

function formatStatus(item: PhoneOccupationRecord): string {
  if (item.received_at) return '已扣费';
  if (item.released === 1) return '超时未扣费';
  if (item.released === 0) return '等待接码中';
  return '-';
}

onMounted(load);
</script>

<template>
  <Card>
    <template #title>消费记录</template>
    <template #subtitle>共 {{ total }} 条，每页 {{ pageSize }} 条</template>
    <template #content>
      <div v-if="loading" class="py-12 text-center text-sm text-slate-400">加载中…</div>
      <div v-else-if="!items.length" class="py-14 text-center">
        <i class="pi pi-receipt text-4xl text-slate-300" />
        <p class="mt-3 font-semibold text-slate-700">暂无消费记录</p>
        <p class="mt-1 text-sm text-slate-400">获取号码后，记录会显示在这里</p>
      </div>
      <div v-else class="overflow-x-auto">
        <table class="w-full min-w-[980px] text-left text-sm">
          <thead class="border-b border-slate-100 text-xs uppercase tracking-wider text-slate-400">
            <tr>
              <th class="px-4 py-3">项目 ID</th>
              <th class="px-4 py-3">项目</th>
              <th class="px-4 py-3">手机号</th>
              <th class="px-4 py-3">验证码</th>
              <th class="px-4 py-3">价格（元）</th>
              <th class="px-4 py-3">状态</th>
              <th class="px-4 py-3">接收时间</th>
              <th class="px-4 py-3">创建时间</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="item in items" :key="item.id" class="hover:bg-slate-50">
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ item.project_id }}</td>
              <td class="px-4 py-4">
                <Tag :value="item.project_name || `#${item.project_id}`" severity="info" />
              </td>
              <td class="px-4 py-4 font-mono font-semibold">{{ item.phone }}</td>
              <td class="px-4 py-4 font-mono font-semibold text-indigo-600">{{ item.verifycode || '-' }}</td>
              <td class="px-4 py-4 font-semibold">{{ formatYuan(item.price) }}</td>
              <td class="px-4 py-4 font-semibold">{{ formatStatus(item) }}</td>
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ fmtDate(item.received_at) }}</td>
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ fmtDate(item.created_at) }}</td>
            </tr>
          </tbody>
        </table>
      </div>
      <Paginator
        v-if="!loading && total > pageSize"
        class="mt-4"
        :rows="pageSize"
        :totalRecords="total"
        :first="(page - 1) * pageSize"
        @page="onPage"
      />
    </template>
  </Card>
</template>
