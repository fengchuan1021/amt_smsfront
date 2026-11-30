<script setup lang="ts">
import { computed, onMounted, ref } from 'vue';
import Button from 'primevue/button';
import Card from 'primevue/card';
import Dropdown from 'primevue/select';
import InputText from 'primevue/inputtext';
import Paginator from 'primevue/paginator';
import Tag from 'primevue/tag';
import { useToast } from 'primevue/usetoast';
import { request } from '@/lib/api';
import { fmtDate, formatYuan } from '@/lib/format';
import { auth } from '@/stores/auth';
import type { Paged, PhoneOccupationRecord, Project } from '@/types';

const toast = useToast();
const projects = ref<Project[]>([]);
const selectedProject = ref<number | null>(null);
const idFilter = ref('');
const refundingId = ref<number | null>(null);
const isAdmin = computed(() => auth.user?.is_admin === true);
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
    if (selectedProject.value) query.set('project_id', String(selectedProject.value));
    const idValue = idFilter.value.trim();
    if (idValue) query.set('id', idValue);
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

async function loadProjects(): Promise<void> {
  const data = await request<Paged<Project>>('/projects?page_size=3000');
  projects.value = data.items;
}

function onProjectChange(): void {
  page.value = 1;
  void load();
}

function onIdFilter(): void {
  page.value = 1;
  void load();
}

async function refund(item: PhoneOccupationRecord): Promise<void> {
  if (refundingId.value !== null) return;
  if (!window.confirm(`确定要为记录 #${item.id}（${formatYuan(item.price)}）退款吗？`)) return;
  refundingId.value = item.id;
  try {
    const res = await request<{ refunded: number; already_refunded: boolean }>(
      `/sms/occupations/${item.id}/refund`,
      { method: 'POST' },
    );
    if (res.already_refunded) {
      toast.add({ severity: 'info', summary: '该记录已退款', life: 2500 });
    } else {
      toast.add({ severity: 'success', summary: '退款成功', detail: `已退款 ${formatYuan(res.refunded)}`, life: 2500 });
    }
    await load();
  } catch (error) {
    toast.add({ severity: 'error', summary: '退款失败', detail: error instanceof Error ? error.message : '请稍后重试', life: 3000 });
  } finally {
    refundingId.value = null;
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

async function init(): Promise<void> {
  try {
    await loadProjects();
  } catch (error) {
    toast.add({ severity: 'error', summary: '加载项目失败', detail: error instanceof Error ? error.message : '请稍后重试', life: 3000 });
  }
  await load();
}

onMounted(init);
</script>

<template>
  <Card>
    <template #title>消费记录</template>
    <template #subtitle>共 {{ total }} 条，每页 {{ pageSize }} 条</template>
    <template #content>
      <div class="mb-4 flex flex-wrap items-center gap-3">
        <label class="shrink-0 text-xs font-bold text-slate-500">项目筛选</label>
        <Dropdown
          v-model="selectedProject"
          :options="projects"
          option-label="name"
          option-value="id"
          show-clear
          filter
          filter-placeholder="搜索项目"
          placeholder="全部项目"
          class="w-full md:w-72"
          @change="onProjectChange"
        />
        <label class="shrink-0 text-xs font-bold text-slate-500">记录 ID</label>
        <InputText
          v-model="idFilter"
          placeholder="按记录 ID 筛选"
          class="w-40"
          @keyup.enter="onIdFilter"
        />
        <Button label="搜索" size="small" severity="secondary" outlined @click="onIdFilter" />
      </div>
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
              <th class="px-4 py-3">ID</th>
              <!-- <th class="px-4 py-3">项目 ID</th> -->
              <th class="px-4 py-3">项目</th>
              <th class="px-4 py-3">手机号</th>
              <th class="px-4 py-3">验证码</th>
              <th class="px-4 py-3">价格（元）</th>
              <th class="px-4 py-3">状态</th>
              <th class="px-4 py-3">接收时间</th>
              <th class="px-4 py-3">创建时间</th>
              <th v-if="isAdmin" class="px-4 py-3">操作</th>
              <!-- <th class="px-4 py-3">售后</th> -->
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="item in items" :key="item.id" class="hover:bg-slate-50">
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ item.id }}</td>
              <!-- <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ item.project_id }}</td> -->
              <td class="px-4 py-4">
                <Tag :value="item.project_name || `#${item.project_id}`" severity="info" />
              </td>
              <td class="px-4 py-4 font-mono font-semibold">{{ item.phone }}</td>
              <td class="px-4 py-4 font-mono font-semibold text-indigo-600">{{ item.verifycode || '-' }}</td>
              <td class="px-4 py-4 font-semibold">{{ formatYuan(item.price) }}</td>
              <td class="px-4 py-4 font-semibold">{{ formatStatus(item) }}</td>
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ fmtDate(item.received_at) }}</td>
              <td class="whitespace-nowrap px-4 py-4 text-slate-500">{{ fmtDate(item.created_at) }}</td>
              <td v-if="isAdmin" class="px-4 py-4">
                <Button
                  label="退款"
                  severity="danger"
                  outlined
                  size="small"
                  :loading="refundingId === item.id"
                  :disabled="item.released !== 1 || !item.received_at"
                  @click="refund(item)"
                />
              </td>
              <!-- <td class="px-4 py-4">
                <Button label="售后" severity="danger" outlined size="small" >售后</Button>
              </td> -->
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
