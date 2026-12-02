<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import SkyFilterDropdown from '@/shared/ui/SkyFilterDropdown/SkyFilterDropdown.vue';

/**
 * Посторінкова навігація таблиць адмінки (`.pagesBar` у Table.vue), відтворена
 * за вимірами живої розмітки: селектор кількості зліва, далі номери зі
 * згортанням у «…».
 *
 * Компонент нічого не завантажує — лише повідомляє, що обрали. Список сторінок
 * рахуємо самі з `total` і `pageSize`: в адмінці його готує бекенд (`json.links`),
 * а наші ендпоінти віддають лише загальну кількість. Курсорні джерела (Prom тощо)
 * загальної кількості не знають — для них є `pageCount`, що має пріоритет.
 */
const props = withDefaults(
  defineProps<{
    /**
     * Скільки всього записів у вибірці (не на сторінці). Можна не передавати,
     * якщо задано `pageCount`.
     */
    total?: number;
    /** Поточна сторінка, з одиниці. */
    page: number;
    pageSize: number;
    /**
     * Кількість сторінок напряму — для курсорної пагінації, де `total` невідомий.
     * Якщо задано, має пріоритет над `total / pageSize`.
     */
    pageCount?: number;
    /** Варіанти для селектора; показуються всі, незалежно від `total`. */
    pageSizeOptions?: number[];
    /**
     * Підпис пункту «показати все». Отримує кількість: `(n) => `Усі ${n}``.
     * Порожній — пункту немає. З'являється, лише поки записів менше за `allLimit`.
     */
    allLabel?: (total: number) => string;
    allLimit?: number;
    /** Скільки сусідніх сторінок показувати обабіч поточної. */
    siblings?: number;
    disabled?: boolean;
  }>(),
  {
    total: 0,
    pageCount: undefined,
    pageSizeOptions: () => [5, 10, 25, 50, 100, 200, 500, 750, 1000],
    allLabel: undefined,
    allLimit: 1000,
    siblings: 1,
    disabled: false,
  },
);

const emit = defineEmits<{
  'update:page': [number];
  'update:pageSize': [number];
}>();

/**
 * Вигляд меню з адмінки. Через інлайнові змінні, а не через клас: панель живе в
 * body, тож тема застосунку на :root інакше перебила б ці значення.
 */
const MENU_VARS = {
  '--sky-filter-panel-padding': '0',
  '--sky-filter-panel-radius': '4px',
  '--sky-filter-panel-bg': '#fff',
  '--sky-filter-panel-shadow': 'none',
};

/** Номер останньої сторінки: явний `pageCount`, інакше — з `total` і `pageSize`. */
const lastPage = computed(() =>
  Math.max(
    1,
    props.pageCount != null
      ? Math.floor(props.pageCount)
      : Math.ceil(props.total / Math.max(1, props.pageSize)),
  ),
);

/** Чи пропонуємо пункт «показати все». */
const hasAll = computed(() => !!props.allLabel && props.total > 0 && props.total <= props.allLimit);

/**
 * Коли на сторінці вміщається все, показуємо це як «Усі N», а не числом, більшим
 * за саму вибірку: «50» при восьми записах виглядає як помилка.
 */
const selectValue = computed(() =>
  hasAll.value && props.pageSize >= props.total ? props.total : props.pageSize,
);

/**
 * Усі варіанти, без відсіву за `total`. Раніше лишались тільки менші за нього, і
 * після вибору розміру, більшого за вибірку, список схлопувався до одного пункту —
 * селектор зникав, і повернути менший розмір було нічим.
 */
const sizeOptions = computed(() => {
  const options = [...props.pageSizeOptions];
  if (hasAll.value) options.push(props.total);
  options.push(selectValue.value);
  return [...new Set(options)].sort((a, b) => a - b);
});

const sizeLabel = (n: number): string =>
  hasAll.value && n === props.total ? props.allLabel!(props.total) : String(n);

/**
 * Скільки пунктів (номерів разом із «…») влазить у ширину. Підбирає `fit()` за
 * реальною розміткою; поки виміряти нема як (немає `ResizeObserver`, елемент
 * схований, happy-dom) — 7, тобто «1 … 9 10 11 … 47», як було до підгону.
 */
const FALLBACK_SLOTS = 7;
const slots = ref(FALLBACK_SLOTS);

/**
 * Номери сторінок із «…» під бюджет `max` пунктів. Обов'язкові — перша, поточна
 * з `siblings` сусідами й остання; решту місця добираємо найменшими номерами
 * підряд. Так виходить «1 2 3 4 5 … 47», поки поточна серед перших, і
 * «1 2 … 9 10 11 … 47», коли вона далі. «…» замість однієї сторінки не ставимо —
 * пункт той самий, тож краще показати номер.
 */
function layout(page: number, last: number, span: number, max: number): (number | '…')[] {
  if (last <= max) return Array.from({ length: last }, (_, i) => i + 1);

  const build = (set: Set<number>): (number | '…')[] => {
    const sorted = [...set].sort((a, b) => a - b);
    const out: (number | '…')[] = [];
    sorted.forEach((p, i) => {
      const prev = sorted[i - 1];
      if (prev !== undefined && p - prev === 2) out.push(prev + 1);
      else if (prev !== undefined && p - prev > 2) out.push('…');
      out.push(p);
    });
    return out;
  };

  const set = new Set([1, last]);
  for (let p = Math.max(1, page - span); p <= Math.min(last, page + span); p++) set.add(p);
  let best = build(set);
  for (let p = 2; p < last; p++) {
    if (set.has(p)) continue;
    set.add(p);
    const next = build(set);
    if (next.length > max) break;
    best = next;
  }
  return best;
}

const pages = computed(() => layout(props.page, lastPage.value, props.siblings, slots.value));

/** Найменший осмислений бюджет: перша, поточна з сусідами, остання і дві «…». */
const minSlots = computed(() => layout(props.page, lastPage.value, props.siblings, 0).length);

const root = ref<HTMLElement | null>(null);
let fitRun = 0;

const overflows = (el: HTMLElement): boolean => el.scrollWidth > el.clientWidth + 1;

/**
 * Двійковий пошук найбільшого бюджету без переповнення. Кожна спроба — ререндер
 * через `nextTick`; усе це мікрозадачі, тож браузер не встигає намалювати
 * проміжні варіанти. Нижче `minSlots` не опускаємось — там уже скрол.
 */
async function fit(): Promise<void> {
  const el = root.value;
  if (!el || el.clientWidth === 0) return;
  const run = ++fitRun;
  // Пункт не вужчий за ~20px, тож більше за ширину/20 перевіряти марно.
  let lo = minSlots.value;
  let hi = Math.max(lo, Math.min(lastPage.value, Math.floor(el.clientWidth / 20)));
  while (lo < hi) {
    const mid = Math.ceil((lo + hi) / 2);
    slots.value = mid;
    await nextTick();
    if (run !== fitRun || !root.value) return;
    if (overflows(root.value)) hi = mid - 1;
    else lo = mid;
  }
  slots.value = lo;
}

// Ширина кореня від вмісту не залежить (flex: 1, min-width: 0), тож зміна
// бюджету спостерігача не смикає — лише справжня зміна місця.
let observer: ResizeObserver | null = null;
onMounted(() => {
  if (typeof ResizeObserver === 'undefined' || !root.value) return;
  observer = new ResizeObserver(() => void fit());
  observer.observe(root.value);
});
onBeforeUnmount(() => observer?.disconnect());

watch(() => [props.page, lastPage.value, props.siblings], () => void fit(), { flush: 'post' });

function goTo(page: number): void {
  if (props.disabled || page === props.page) return;
  emit('update:page', page);
}

function pick(size: number, close: () => void): void {
  close();
  if (size !== selectValue.value) emit('update:pageSize', size);
}
</script>

<template>
  <div ref="root" class="sky-pagination">
    <SkyFilterDropdown
      v-if="sizeOptions.length > 1"
      class="sky-pagination__size"
      trigger-class="sky-pagination__size-btn"
      panel-class="sky-pagination__menu"
      :panel-vars="MENU_VARS"
      :title="sizeLabel(selectValue)"
      :width="160"
      :disabled="disabled"
    >
      <template #trigger>
        <span class="sky-pagination__size-value">{{ sizeLabel(selectValue) }}</span>
        <i class="sky-pagination__size-caret" aria-hidden="true" />
      </template>
      <template #default="{ close }">
        <ul class="sky-pagination__list">
          <li v-for="n in sizeOptions" :key="n" class="sky-pagination__item">
            <button type="button" class="sky-pagination__item-btn" @mousedown.prevent @click="pick(n, close)">
              {{ sizeLabel(n) }}
            </button>
          </li>
        </ul>
      </template>
    </SkyFilterDropdown>

    <template v-for="(p, i) in pages">
      <button
        v-if="p !== '…'"
        :key="`p${p}`"
        type="button"
        class="sky-pagination__page"
        :class="{ 'is-current': p === page }"
        :style="i === 0 && sizeOptions.length > 1 ? { marginLeft: '5px' } : undefined"
        :disabled="disabled"
        :aria-current="p === page ? 'page' : undefined"
        @mousedown.prevent
        @click="goTo(p)"
      >
        {{ p }}
      </button>
      <span v-else :key="`gap${i}`" class="sky-pagination__gap">…</span>
    </template>
  </div>
</template>

<style scoped>
/* Усі числа нижче зняті з живої розмітки адмінки, а не підібрані на око. */
.sky-pagination {
  display: flex;
  align-items: center;
  /* Займає все вільне місце, а не ширину вмісту: від цієї ширини рахується,
     скільки номерів влазить. Тож вона мусить не залежати від самих номерів. */
  flex: 1 1 0%;
  min-width: 0;
  max-width: 100%;
  height: var(--sky-pagination-height, 48px);
  overflow: auto;
  font-size: var(--sky-pagination-font-size, 12pt);
  line-height: var(--sky-pagination-line-height, 15px);
}

/* Не стискатись, а переповнювати: інакше флекс з'їдає падінги номерів, і
   переповнення, за яким `fit()` міряє, настає надто пізно. */
.sky-pagination > * {
  flex-shrink: 0;
}

/* Рамка — на обгортці, а кнопка всередині світло-сіра: так само, як
   `.selectorPageLimit` навколо Bootstrap-івського `.btn-light`. Флекс тут не для
   розкладки: в адмінці обгортка — це `.btn-group`, тобто `inline-flex`, і саме
   він тягне кнопку рівно під рамку. Без нього кнопка лишалась на власні 38px і
   вилазила на піксель за нижній бордер. */
.sky-pagination__size {
  display: inline-flex;
  width: fit-content;
  height: 38px;
  margin-left: 5px;
  border: 1px solid var(--sky-pagination-border, #a9a9a9);
  border-radius: 5px;
  background: transparent;
}

.sky-pagination__size :deep(.sky-pagination__size-btn) {
  /* Не 38px: висоту дає розтягування по флексу — 36px усередині рамки, як в
     адмінці. Явне `auto` потрібне, щоб перебити висоту з SkyFilterDropdown. */
  height: auto;
  padding: 6px 12px;
  border: 1px solid var(--sky-pagination-size-bg, #f8f9fa);
  border-radius: 4px;
  background: var(--sky-pagination-size-bg, #f8f9fa);
  font-size: inherit;
  line-height: 24px;
  color: inherit;
}

.sky-pagination__size-value {
  font-weight: 500;
  color: var(--sky-pagination-accent, #106090);
  white-space: nowrap;
}

/* Стрілка дропапа — та сама, що в адмінці: бокс 20×8, фон 19×12, повернутий. */
.sky-pagination__size-caret {
  position: relative;
  left: 5px;
  top: 2px;
  display: inline-block;
  width: 20px;
  height: 8px;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 452 452'%3E%3Cpath fill='%23000' d='M226 355c-8 0-16-3-22-9L9 151c-12-12-12-32 0-45s32-12 45 0l172 172L398 106c12-12 32-12 45 0s12 32 0 45L248 345c-6 6-14 10-22 10z'/%3E%3C/svg%3E")
    no-repeat right;
  background-size: 19px 12px;
  transform: rotate(180deg);
}

/* Висота задана числом, а не сумою паддингів і рядка. В адмінці номери — це
   `<a>`, і там 10/11px паддингів навколо 15px рядка дають 36px. Повторювати цю
   арифметику кнопкою виявилось крихко: `font: inherit` — скорочення, і глобальний
   `button { line-height: 1.5 !important }` у застосунку-споживачі його перебиває,
   роздуваючи кнопку до 47px. Тепер типографіка на розмір не впливає взагалі. */
.sky-pagination__page {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: var(--sky-pagination-page-height, 36px);
  padding: 0 10px;
  margin-right: 1px;
  border: none;
  border-radius: 5px;
  background: transparent;
  font: inherit;
  font-weight: 500;
  color: var(--sky-pagination-accent, #106090);
  cursor: pointer;
}

.sky-pagination__page {
  outline: none;
  -webkit-tap-highlight-color: transparent;
}

.sky-pagination__page:focus-visible {
  outline: 2px solid #0d6efd;
  outline-offset: 2px;
}

/* Єдиний ефект наведення в адмінці — підкреслення: номери там `<a>`, і Bootstrap
   лишає їм рівно його. Ані фону, ані зміни кольору. */
.sky-pagination__page:hover:not(:disabled):not(.is-current) {
  text-decoration: underline;
}

.sky-pagination__page:disabled {
  cursor: default;
  opacity: 0.5;
}

/* Поточна відрізняється ЛИШЕ рамкою: колір той самий #106090 — перевірено
   піксельним семплом зі скріншота адмінки, де `.pagesBar .pageButton` б'є
   `.pageButton_current` за специфічністю. Падінги не компенсуємо: там кнопка з
   рамкою теж на 2px вища, і центрування по флексу це ховає. */
/* Рамка додає 2px, тож щоб зовні лишалось 38px як в адмінці, висоту задаємо
   явно — box-sizing тут border-box. */
.sky-pagination__page.is-current {
  height: calc(var(--sky-pagination-page-height, 36px) + 2px);
  border: 1px solid var(--sky-pagination-border, #a9a9a9);
  cursor: default;
}

.sky-pagination__gap {
  padding: 0;
}
</style>

<style>
/* Меню телепортується в body, тож scoped-правила до нього не дістають. */
.sky-pagination__menu {
  min-width: 160px;
  border: 1px solid rgba(0, 0, 0, 0.15);
  font-size: 12pt;
}

.sky-pagination__menu .sky-pagination__list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.sky-pagination__menu .sky-pagination__item {
  padding: 5px;
}

.sky-pagination__menu .sky-pagination__item-btn {
  display: block;
  width: 100%;
  padding: 4px 24px;
  border: none;
  background: transparent;
  font: inherit;
  color: #212529;
  text-align: left;
  white-space: nowrap;
  cursor: pointer;
}

.sky-pagination__menu .sky-pagination__item-btn {
  outline: none;
  -webkit-tap-highlight-color: transparent;
}

.sky-pagination__menu .sky-pagination__item-btn:focus-visible {
  outline: 2px solid var(--sky-filter-accent, #106090);
  outline-offset: 2px;
}

.sky-pagination__menu .sky-pagination__item:hover {
  background: #0e7fe1;
}

.sky-pagination__menu .sky-pagination__item:hover .sky-pagination__item-btn {
  color: #fff;
}
</style>
