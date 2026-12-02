<script setup lang="ts">
import type { Database } from '~/types/database.types'

definePageMeta({ layout: false })

const client = useSupabaseClient<Database>()
const user = useSupabaseUser()
const isLoggedIn = computed(() => !!user.value)

const { data: academicYears, error: academicYearsError } = await useAsyncData('print-academic-years', async () => {
  let query = client
    .from('academic_years')
    .select('id, name, start_date, is_active')
    .order('start_date', { ascending: false })

  if (!isLoggedIn.value) {
    query = query.eq('is_active', true)
  }

  const { data, error } = await query
  if (error) throw error
  if (!data?.some(year => year.is_active)) {
    throw createError({ statusCode: 404, statusMessage: 'Nie znaleziono aktywnego roku szkolnego.' })
  }

  return data
})

if (academicYearsError.value) throw academicYearsError.value
if (!academicYears.value) {
  throw createError({ statusCode: 500, statusMessage: 'Nie udało się pobrać lat szkolnych.' })
}

const activeYear = academicYears.value.find(year => year.is_active)
if (!activeYear) {
  throw createError({ statusCode: 404, statusMessage: 'Nie znaleziono aktywnego roku szkolnego.' })
}

const selectedYearId = ref(activeYear.id)

const { data: printData, error: printDataError, pending: printDataPending } = await useAsyncData('print-calendar-data', async () => {
  const selectedYear = academicYears.value?.find(year => year.id === selectedYearId.value)
  if (!selectedYear) {
    throw createError({ statusCode: 400, statusMessage: 'Wybrany rok szkolny nie istnieje.' })
  }

  const { data: events, error: eventsError } = await client
    .from('events')
    .select('*, event_categories(*)')
    .eq('academic_year_id', selectedYear.id)
    .order('start_date', { ascending: true })

  if (eventsError) throw eventsError

  return {
    schoolYearStart: Number(selectedYear.start_date.slice(0, 4)),
    events
  }
}, {
  watch: [selectedYearId]
})

if (printDataError.value) throw printDataError.value
if (!printData.value) {
  throw createError({ statusCode: 500, statusMessage: 'Nie udało się pobrać danych kalendarza.' })
}

const schoolYearStart = computed(() => printData.value?.schoolYearStart ?? 0)
const events = computed(() => printData.value?.events ?? [])
const { monthsGrid, getPracticeLineClass } = useSchoolYearCalendar(schoolYearStart, events)

const normalizeCategoryName = (name: string) =>
  name.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase()

const sortEventsByDate = (items: typeof events.value) =>
  [...items].sort((a, b) => a.start_date.localeCompare(b.start_date))

const isMeetingOrConsultation = (event: (typeof events.value)[number]) => {
  const searchText = normalizeCategoryName(
    `${event.title} ${event.event_categories?.name ?? ''}`
  )
  return ['konsultac', 'zebran', 'rodzic'].some(fragment => searchText.includes(fragment))
}

const getEventsByCategoryColor = (color: string) => {
  const allowedTitleKeywords = color === 'yellow'
    ? ['zajec dydaktycznych']
    : color === 'orange'
      ? [
          'wszystkich',
          'konferencja',
          'dzien otwarty',
          'matur',
          'egzamin',
          'bozym ciele'
        ]
      : []

  return sortEventsByDate(events.value.filter(event => {
    const title = normalizeCategoryName(event.title)
    return event.event_categories?.color?.toLowerCase() === color
      && !isMeetingOrConsultation(event)
      && allowedTitleKeywords.some(keyword => title.includes(keyword))
  }))
}

const getEventsByCategoryName = (...fragments: string[]) => {
  const normalizedFragments = fragments.map(normalizeCategoryName)
  return sortEventsByDate(events.value.filter(event => {
    const categoryName = normalizeCategoryName(event.event_categories?.name ?? '')
    return normalizedFragments.some(fragment => categoryName.includes(fragment))
  }))
}

const semesterEvents = computed(() => {
  const firstSemesterEndDates = events.value
    .filter(event => {
      const title = normalizeCategoryName(event.title)
      const isFirstSemester = (title.includes('i polrocza') && !title.includes('ii polrocza'))
        || title.includes('pierwszego polrocza')
      return isFirstSemester
        && (title.includes('zakonczenie') || title.includes('koniec'))
    })
    .map(event => event.start_date)
    .sort()
  const firstSemesterEndDate = firstSemesterEndDates[firstSemesterEndDates.length - 1]
    ?? `${schoolYearStart.value + 1}-01-15`
  const summaryKeywords = [
    'rozpoczecie',
    'oddawania krwi',
    'dzien otwarty',
    'przerwa',
    'ferie',
    'zajec dydaktycznych',
    'zakonczenie'
  ]

  const result = {
    first: [] as typeof events.value,
    second: [] as typeof events.value
  }

  for (const event of events.value) {
    const title = normalizeCategoryName(event.title)
    if (isMeetingOrConsultation(event)) continue
    if (!summaryKeywords.some(keyword => title.includes(keyword))) continue

    if (event.start_date <= firstSemesterEndDate) {
      result.first.push(event)
    } else {
      result.second.push(event)
    }
  }

  result.first = sortEventsByDate(result.first)
  result.second = sortEventsByDate(result.second)

  return result
})

const formatRange = (start: string, end?: string | null) => {
  const fmt = (d: string) => {
    const [y, m, day] = d.split('-')
    return `${day}.${m}.${y}`
  }
  if (!end || start === end) return fmt(start)
  const [y1, m1, d1] = start.split('-')
  const [y2, m2, d2] = end.split('-')
  if (m1 === m2 && y1 === y2) return `${d1}-${d2}.${m1}.${y1}`
  return `${fmt(start)} – ${fmt(end)}`
}

const fitSheetToPage = () => {
  const sheet = document.querySelector<HTMLElement>('.sheet')
  if (!sheet) return

  const scale = Math.min(
    1,
    sheet.clientHeight / sheet.scrollHeight,
    sheet.clientWidth / sheet.scrollWidth
  )
  sheet.style.transform = `scale(${scale})`
}

const resetSheetScale = () => {
  const sheet = document.querySelector<HTMLElement>('.sheet')
  if (sheet) sheet.style.transform = ''
}

const triggerPrint = () => window.print()

onMounted(() => {
  window.addEventListener('beforeprint', fitSheetToPage)
  window.addEventListener('afterprint', resetSheetScale)
})
onBeforeUnmount(() => {
  window.removeEventListener('beforeprint', fitSheetToPage)
  window.removeEventListener('afterprint', resetSheetScale)
})
</script>

<template>
  <div class=" min-h-screen p-4 print:p-0 print:bg-white text-black font-sans">
    <!-- Pasek akcji widoczny tylko na ekranie -->
    <div class="sticky top-0 z-30 max-w-[297mm] mx-auto mb-4 flex justify-between items-center bg-white p-3 rounded-lg shadow print:hidden">
      <span class="text-sm font-medium text-neutral-700">Podgląd wydruku A4 (poziomo)</span>
      <label v-if="isLoggedIn" class="flex items-center gap-2 text-sm font-medium text-neutral-700">
        Rok szkolny
        <select
          v-model="selectedYearId"
          class="rounded-md border border-neutral-300 bg-white px-3 py-2 text-sm"
          aria-label="Wybierz rok szkolny do wyświetlenia i drukowania"
        >
          <option v-for="year in academicYears" :key="year.id" :value="year.id">
            {{ year.name }}
          </option>
        </select>
      </label>
      <span v-if="printDataError" class="text-sm text-red-600" role="alert">
        Nie udało się pobrać danych wybranego roku szkolnego.
      </span>
      <UButton
        icon="i-lucide-printer"
        color="primary"
        :disabled="printDataPending || !!printDataError"
        @click="triggerPrint"
      >
        Drukuj / Zapisz jako PDF
      </UButton>
    </div>

    <div v-if="printDataPending" class="mx-auto max-w-[297mm] bg-white p-6 text-center print:hidden">
      Ładowanie kalendarza...
    </div>
    <!-- Arkusz A4 Landscape -->
    <div
      v-else-if="!printDataError"
      class="sheet bg-white mx-auto w-[297mm] min-h-[210mm] p-[6mm] shadow-lg print:shadow-none print:w-full flex flex-col justify-between text-[9px] leading-tight"
    >
      
      <!-- NAGŁÓWEK -->
      <header class="sticky top-0 z-20 flex items-center justify-between bg-white px-6 mb-2 print:static">
        <img src="/logo-zs4.png" alt="Logo ZS4" class="h-14 w-auto object-contain" />
        <div class="text-center font-serif">
          <h1 class="text-[15px] font-bold tracking-wide uppercase">
            Zespół Szkół nr 4 im. Janusza Groszkowskiego<br />w Tychach
          </h1>
          <h2 class="text-[13px] font-bold tracking-wider uppercase mt-1">
            Kalendarz Roku Szkolnego {{ schoolYearStart }}/{{ schoolYearStart + 1 }}
          </h2>
        </div>
        <img src="/herb-tychy.png" alt="Herb Tychów" class="h-14 w-auto object-contain" />
      </header>

      <!-- ŚRODEK: 12 MIESIĘCY + PRAWA KOLUMNA -->
      <div class="grid grid-cols-12 gap-3 items-start">
        <!-- 12 miesięcy (9 kolumn z 12) -->
        <div class="col-span-9 grid grid-cols-4 gap-x-2.5 gap-y-2">
          <div v-for="m in monthsGrid" :key="m.label" class="flex flex-col">
            <table class="w-full border-collapse border-[1.5px] border-black text-center table-fixed">
              <thead>
                <tr>
                  <th colspan="7" class="bg-[#d96b27] text-white font-bold py-0.5 text-[10px] border-b border-black">
                    {{ m.label }}
                  </th>
                </tr>
                <tr class="bg-white font-bold border-b border-black text-[8.5px]">
                  <th class="border-r border-black py-0.5">Pn</th>
                  <th class="border-r border-black py-0.5">Wt</th>
                  <th class="border-r border-black py-0.5">Śr</th>
                  <th class="border-r border-black py-0.5">Cz</th>
                  <th class="border-r border-black py-0.5">Pt</th>
                  <th class="border-r border-black py-0.5">Sb</th>
                  <th class="py-0.5">Nd</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(week, wIdx) in m.weeks" :key="wIdx" class="border-b border-black">
                  <td
                    v-for="(cell, dIdx) in week"
                    :key="dIdx"
                    class="border-r border-black h-[15px] relative p-0 font-medium text-[8.5px]"
                    :class="cell.isWeekend ? 'bg-[#94a3b8]' : ''"
                    :style="cell.bgColor ? { backgroundColor: cell.bgColor } : {}"
                  >
                    <!-- Trójkątny podział dla dni z dwoma kolorami (np. 15 stycznia) -->
                    <div
                      v-if="cell.bgColor && cell.secondaryBgColor"
                      class="absolute inset-0"
                      :style="{
                        backgroundColor: cell.secondaryBgColor,
                        clipPath: 'polygon(100% 0, 100% 100%, 0 100%)'
                      }"
                    ></div>
                    <svg
                      v-if="cell.lineClass"
                      :class="cell.lineClass"
                      class="absolute inset-0 h-full w-full pointer-events-none"
                      viewBox="0 0 100 100"
                      preserveAspectRatio="none"
                      aria-hidden="true"
                    >
                      <line
                        x1="0"
                        y1="100"
                        x2="100"
                        y2="0"
                        stroke="currentColor"
                        stroke-width="1"
                        vector-effect="non-scaling-stroke"
                      />
                    </svg>
                    <span class="relative z-10">{{ cell.dayNumber || '' }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
            <div class="text-center text-[8px] mt-0.5 font-medium">
              {{ m.schoolDaysCount }} dni szkolnych
            </div>
          </div>
        </div>

        <!-- PRAWA RAMKA: LEGENDA + PÓŁROCZA (3 kolumny z 12) -->
        <aside class="col-span-3 border-[1.5px] border-black p-2 space-y-2 text-[8px]">
          <div class="space-y-1">
            <div class="flex items-center gap-2">
              <span class="w-3.5 h-2.5 border border-black bg-[#ff0000] shrink-0"></span>
              <span>dni ustawowo wolne</span>
            </div>
            <div class="flex items-start gap-2">
              <span class="w-3.5 h-2.5 border border-black bg-[#ffff00] shrink-0 mt-0.5"></span>
              <div>
                <div>rozpoczęcie i zakończenie zajęć dydaktycznych:</div>
                <ul class="list-disc pl-4">
                  <li v-for="ev in getEventsByCategoryColor('yellow')" :key="ev.id">
                    {{ formatRange(ev.start_date) }} – {{ ev.title }}
                  </li>
                </ul>
              </div>
            </div>
            <div class="flex items-start gap-2">
              <span class="w-3.5 h-2.5 border border-black bg-[#f8cbad] shrink-0 mt-0.5"></span>
              <div>
                <div>dni wolne od zajęć dydaktycznych, w tym:</div>
                <ul class="list-disc pl-4">
                  <li v-for="ev in getEventsByCategoryColor('orange')" :key="ev.id">
                    {{ formatRange(ev.start_date, ev.end_date) }} – {{ ev.title }}
                  </li>
                </ul>
              </div>
            </div>
          </div>

          <div class="space-y-1 pt-1">
            <div class="font-bold uppercase text-[8.5px]">Pierwsze Półrocze</div>
            <div v-for="ev in semesterEvents.first" :key="ev.id">
              <strong>{{ formatRange(ev.start_date, ev.end_date) }}</strong> – {{ ev.title }}
            </div>
            <div v-if="semesterEvents.first.length === 0" class="text-neutral-500">
              Brak wydarzeń
            </div>
          </div>

          <div class="space-y-1 pt-1">
            <div class="font-bold uppercase text-[8.5px]">Drugie Półrocze</div>
            <div v-for="ev in semesterEvents.second" :key="ev.id">
              <strong>{{ formatRange(ev.start_date, ev.end_date) }}</strong> – {{ ev.title }}
            </div>
            <div v-if="semesterEvents.second.length === 0" class="text-neutral-500">
              Brak wydarzeń
            </div>
          </div>
        </aside>
      </div>

      <!-- DOLNA SEKCJA: RADY, PRAKTYKI, ZEBRANIA, EGZAMINY -->
      <footer class="mt-2 grid grid-cols-12 gap-3 text-[8px]">
        <!-- Kolumna 1: Rada klasyfikacyjna + Praktyki -->
        <div class="col-span-3 space-y-2">
          <div>
            <div class="flex items-center gap-1.5 font-bold mb-0.5">
              <span class="w-3.5 h-2.5 border border-black bg-[#00b050] inline-block"></span>
              <span>rada klasyfikacyjna</span>
            </div>
            <div class="pl-5 space-y-0.5">
              <div v-for="ev in getEventsByCategoryName('rada')" :key="ev.id">
                {{ formatRange(ev.start_date) }} – {{ ev.title }}
              </div>
            </div>
          </div>

          <div>
            <div class="font-bold pl-5 mb-0.5">praktyki zawodowe klasy:</div>
            <div class="space-y-0.5">
              <div v-for="(ev, index) in getEventsByCategoryName('praktyki')" :key="ev.id" class="flex items-center gap-1.5">
                <span class="relative w-3.5 h-2.5 overflow-hidden border border-black inline-block" :class="getPracticeLineClass(index)">
                  <svg
                    class="absolute inset-0 h-full w-full"
                    viewBox="0 0 100 100"
                    preserveAspectRatio="none"
                    aria-hidden="true"
                  >
                    <line
                      x1="0"
                      y1="100"
                      x2="100"
                      y2="0"
                      stroke="currentColor"
                      stroke-width="1"
                      vector-effect="non-scaling-stroke"
                    />
                  </svg>
                </span>
                <span>{{ ev.title }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Kolumna 2: Zebrania z rodzicami + Konsultacje -->
        <div class="col-span-3 space-y-2">
          <div>
            <div class="flex items-center gap-1.5 font-bold mb-0.5">
              <span class="w-3.5 h-2.5 border border-black bg-[#00b0f0] inline-block"></span>
              <span>zebrania z rodzicami</span>
            </div>
            <div class="pl-5 space-y-0.5">
              <div v-for="ev in getEventsByCategoryName('zebranie')" :key="ev.id" class="flex justify-between pr-4">
                <span>{{ formatRange(ev.start_date) }} ({{ ev.title }})</span>
                <span v-if="ev.start_time">g. {{ ev.start_time.substring(0, 5) }}</span>
              </div>
            </div>
          </div>

          <div>
            <div class="flex items-center gap-1.5 font-bold mb-0.5">
              <span class="w-3.5 h-2.5 border border-black bg-[#00b0f0] inline-block"></span>
              <span>konsultacje</span>
            </div>
            <div class="pl-5 space-y-0.5">
              <div v-for="ev in getEventsByCategoryName('konsultacje')" :key="ev.id" class="flex justify-between pr-4">
                <span>{{ formatRange(ev.start_date) }} ({{ ev.title }})</span>
                <span v-if="ev.start_time">g. {{ ev.start_time.substring(0, 5) }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Kolumna 3: Egzaminy pisemne i praktyczne zima -->
        <div class="col-span-3 space-y-2">
          <div>
            <div class="font-bold mb-0.5">egzaminy zawodowe – część pisemna (sesja / klasa):</div>
            <div v-for="ev in getEventsByCategoryName('pisemna')" :key="ev.id">
              {{ formatRange(ev.start_date, ev.end_date) }} {{ ev.title }}
            </div>
          </div>
          <div>
            <div class="font-bold mb-0.5">egzaminy zawodowe – część praktyczna sesja zimowa, kwalifikacje</div>
            <div v-for="ev in getEventsByCategoryName('praktyczna zima', 'sesja zimowa')" :key="ev.id" class="grid grid-cols-12">
              <span class="col-span-5">{{ formatRange(ev.start_date, ev.end_date) }}</span>
              <span class="col-span-7">– {{ ev.title }}</span>
            </div>
          </div>
        </div>

        <!-- Kolumna 4: Egzaminy praktyczne lato -->
        <div class="col-span-3">
          <div class="font-bold mb-0.5">egzaminy zawodowe – część praktyczna sesja letnia, kwalifikacje</div>
          <div v-for="ev in getEventsByCategoryName('praktyczna lato', 'sesja letnia')" :key="ev.id" class="grid grid-cols-12">
            <span class="col-span-5">{{ formatRange(ev.start_date, ev.end_date) }}</span>
            <span class="col-span-7">– {{ ev.title }}</span>
          </div>
        </div>
      </footer>
      <div class="text-center text-[7.5px] text-neutral-700 mt-1">
        Made by Bartosz Kiszewski teacher ZS nr 4 im. J. Groszkowskiego
      </div>
    </div>
  </div>
</template>
<style>
.sheet {
  transform-origin: top left;
}

.line-purple {
  color: #a855f7;
}

.line-blue {
  color: #0284c7;
}

.line-green {
  color: #16a34a;
}

/* Wymuszenie drukowania kolorów tła w przeglądarce */
@media print {
  @page {
    size: A4 landscape;
    margin: 0;
  }

  html,
  body {
    width: 297mm;
    height: 210mm;
    margin: 0 !important;
    overflow: hidden;
  }

  main {
    min-height: 0 !important;
    padding: 0 !important;
  }

  .sheet {
    box-sizing: border-box;
    width: 297mm !important;
    height: 210mm !important;
    min-height: 0 !important;
    margin: 0 !important;
    padding: 4mm !important;
    overflow: hidden;
    break-after: avoid-page;
    page-break-after: avoid;
  }

  .sheet td {
    height: 12px !important;
  }

  .sheet header,
  .sheet table,
  .sheet aside,
  .sheet footer {
    break-inside: avoid-page;
    page-break-inside: avoid;
  }

  body {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }
}
</style>