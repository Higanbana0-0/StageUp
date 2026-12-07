<template>
  <div class="min-h-screen bg-slate-950 text-slate-100 font-sans">
    <!-- Navbar -->
    <nav
      class="border-b border-slate-800 bg-slate-900/80 backdrop-blur sticky top-0 z-10"
    >
      <div
        class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between"
      >
        <div class="flex items-center gap-2 text-indigo-400 font-bold text-xl">
          <Icon name="lucide:music" class="w-6 h-6" />
          <span>StageUp</span>
        </div>
        <div class="flex items-center gap-4 text-sm">
          <NuxtLink to="/" class="text-white font-medium">หน้าแรก</NuxtLink>
          <NuxtLink
            to="/login"
            class="px-4 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white font-medium transition"
          >
            เข้าสู่ระบบ
          </NuxtLink>
        </div>
      </div>
    </nav>

    <!-- Hero & Search Section -->
    <header class="max-w-6xl mx-auto px-4 py-12">
      <div class="text-center max-w-2xl mx-auto space-y-4">
        <span
          class="inline-block px-3 py-1 rounded-full bg-indigo-500/10 text-indigo-400 text-xs font-medium border border-indigo-500/20"
        >
          ค้นหาห้องซ้อมใกล้ตัว & หาเพื่อนร่วมวง
        </span>
        <h1 class="text-3xl md:text-5xl font-extrabold tracking-tight">
          จองห้องซ้อมดนตรี
          <span class="text-indigo-400">และเติมเต็มวงของคุณ</span>
        </h1>
        <p class="text-slate-400 text-sm md:text-base">
          เช็กห้องว่างแบบเรียลไทม์ เลือกเครื่องดนตรีที่เล่น
          หรือสร้างปาร์ตี้สาธารณะเพื่อหาคนมาเติมตำแหน่งที่ขาดในพื้นที่ใกล้คุณ
        </p>
      </div>

      <!-- Search / Filter Box -->
      <div
        class="mt-8 max-w-4xl mx-auto bg-slate-900 border border-slate-800 p-4 rounded-2xl shadow-xl grid grid-cols-1 md:grid-cols-4 gap-3"
      >
        <div>
          <label class="text-xs text-slate-400 block mb-1"
            >พื้นที่ / ระยะทาง</label
          >
          <select
            v-model="selectedArea"
            class="w-full bg-slate-800 border border-slate-700 rounded-lg px-3 py-2 text-sm focus:outline-none focus:border-indigo-500"
          >
            <option value="all">ใกล้ฉันทั้งหมด (ภายใน 10 กม.)</option>
            <option value="สมุทรสาคร">สมุทรสาคร / กระทุ่มแบน</option>
            <option value="บางแค">บางแค / หนองแขม</option>
            <option value="สยาม">สยาม / ปทุมวัน</option>
          </select>
        </div>

        <div>
          <label class="text-xs text-slate-400 block mb-1"
            >เครื่องดนตรีที่เล่น</label
          >
          <select
            v-model="selectedInstrument"
            class="w-full bg-slate-800 border border-slate-700 rounded-lg px-3 py-2 text-sm focus:outline-none focus:border-indigo-500"
          >
            <option value="all">ทุกตำแหน่ง</option>
            <option value="กีตาร์">กีตาร์ (Guitar)</option>
            <option value="เบส">เบส (Bass)</option>
            <option value="กลอง">กลอง (Drums)</option>
            <option value="ร้องนำ">ร้องนำ (Vocal)</option>
          </select>
        </div>

        <div>
          <label class="text-xs text-slate-400 block mb-1">สถานะห้องซ้อม</label>
          <select
            v-model="onlyAvailable"
            class="w-full bg-slate-800 border border-slate-700 rounded-lg px-3 py-2 text-sm focus:outline-none focus:border-indigo-500"
          >
            <option :value="false">แสดงทั้งหมด</option>
            <option :value="true">เฉพาะห้องที่ว่างตอนนี้</option>
          </select>
        </div>

        <div class="flex items-end">
          <button
            @click="getLocation"
            class="w-full py-2 px-4 rounded-lg bg-indigo-600 hover:bg-indigo-500 font-medium text-sm flex items-center justify-center gap-2 transition"
          >
            <Icon name="lucide:map-pin" class="w-4 h-4" />
            <span>เช็กพิกัดใกล้ฉัน</span>
          </button>
        </div>
      </div>
      <p
        v-if="locationStatus"
        class="text-center text-xs text-emerald-400 mt-3"
      >
        {{ locationStatus }}
      </p>
    </header>

    <!-- Main Content: 2 Columns -->
    <main
      class="max-w-6xl mx-auto px-4 pb-16 grid grid-cols-1 lg:grid-cols-2 gap-8"
    >
      <!-- Column 1: Nearby Studios -->
      <section class="space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="text-xl font-bold flex items-center gap-2">
            <Icon name="lucide:radio" class="w-5 h-5 text-indigo-400" />
            <span>ห้องซ้อมดนตรีใกล้คุณ</span>
          </h2>
          <span class="text-xs text-slate-400"
            >{{ filteredStudios.length }} ร้าน</span
          >
        </div>

        <div
          v-for="studio in filteredStudios"
          :key="studio.id"
          class="bg-slate-900 border border-slate-800 rounded-xl p-4 hover:border-slate-700 transition"
        >
          <div class="flex justify-between items-start">
            <div>
              <h3 class="font-bold text-lg">{{ studio.name }}</h3>
              <p class="text-xs text-slate-400 flex items-center gap-1 mt-1">
                <Icon
                  name="lucide:navigation"
                  class="w-3.5 h-3.5 text-indigo-400"
                />
                {{ studio.area }} • ห่างจากคุณ {{ studio.distance }} กม.
              </p>
            </div>
            <span
              :class="
                studio.available
                  ? 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20'
                  : 'bg-rose-500/10 text-rose-400 border-rose-500/20'
              "
              class="text-xs px-2.5 py-1 rounded-full border font-medium"
            >
              {{ studio.available ? "ว่างพร้อมจอง" : "เต็มชั่วคราว" }}
            </span>
          </div>

          <div class="mt-3 flex flex-wrap gap-1.5">
            <span
              v-for="gear in studio.gears"
              :key="gear"
              class="text-xs bg-slate-800 text-slate-300 px-2 py-0.5 rounded"
            >
              {{ gear }}
            </span>
          </div>

          <div
            class="mt-4 pt-3 border-t border-slate-800 flex items-center justify-between"
          >
            <span class="text-sm font-semibold text-indigo-400"
              >{{ studio.price }} บาท / ชม.</span
            >
            <button
              :disabled="!studio.available"
              class="px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800 hover:bg-indigo-600 disabled:opacity-40 disabled:hover:bg-slate-800 transition"
            >
              เลือกเวลาจอง
            </button>
          </div>
        </div>
      </section>

      <!-- Column 2: Public Jamming Parties -->
      <section class="space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="text-xl font-bold flex items-center gap-2">
            <Icon name="lucide:users" class="w-5 h-5 text-amber-400" />
            <span>ปาร์ตี้เปิดรับคนร่วมวง</span>
          </h2>
          <button
            class="text-xs bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-3 py-1.5 rounded-lg transition"
          >
            + สร้างปาร์ตี้
          </button>
        </div>

        <div
          v-for="party in filteredParties"
          :key="party.id"
          class="bg-slate-900 border border-slate-800 rounded-xl p-4 hover:border-slate-700 transition"
        >
          <div class="flex justify-between items-start">
            <div>
              <span
                class="text-[11px] uppercase tracking-wider text-amber-400 font-semibold"
                >{{ party.genre }}</span
              >
              <h3 class="font-bold text-lg mt-0.5">{{ party.title }}</h3>
              <p class="text-xs text-slate-400 mt-1">
                ร้าน: {{ party.studioName }} ({{ party.area }}) •
                {{ party.time }}
              </p>
            </div>
          </div>

          <div class="mt-3">
            <p class="text-xs text-slate-400 mb-2">
              ตำแหน่งที่ยังว่าง (กดเพื่อเข้าร่วม):
            </p>
            <div class="flex flex-wrap gap-2">
              <button
                v-for="role in party.missingRoles"
                :key="role"
                @click="joinParty(party.title, role)"
                class="text-xs px-3 py-1.5 rounded-lg bg-amber-500/10 text-amber-300 border border-amber-500/30 hover:bg-amber-500 hover:text-slate-950 font-medium transition flex items-center gap-1"
              >
                <Icon name="lucide:plus-circle" class="w-3.5 h-3.5" />
                <span>{{ role }}</span>
              </button>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const selectedArea = ref("all");
const selectedInstrument = ref("all");
const onlyAvailable = ref(false);
const locationStatus = ref("");

// ข้อมูลจำลองร้านห้องซ้อม (เดี๋ยวขั้นต่อไปเราจะดึงจาก Supabase จริง)
const studios = ref([
  {
    id: 1,
    name: "SoundWave Studio",
    area: "สมุทรสาคร",
    distance: 1.8,
    price: 250,
    available: true,
    gears: ["กลอง Pearl", "ตู้ Marshall", "เบส Fender"],
  },
  {
    id: 2,
    name: "Groove Box Rehearsal",
    area: "บางแค",
    distance: 4.5,
    price: 300,
    available: true,
    gears: ["กลอง Tama", "คีย์บอร์ด Roland", "ไมค์ Shure"],
  },
  {
    id: 3,
    name: "RockYard Music Space",
    area: "สมุทรสาคร",
    distance: 6.2,
    price: 220,
    available: false,
    gears: ["กลอง Yamaha", "ตู้ Fender"],
  },
]);

// ข้อมูลจำลองปาร์ตี้หาคนเข้าวง
const parties = ref([
  {
    id: 1,
    title: "ซ้อมเพลงร็อกยุค 2000s เน้นสนุก",
    genre: "Rock / Alternative",
    studioName: "SoundWave Studio",
    area: "สมุทรสาคร",
    time: "วันนี้ 19:00 - 21:00",
    missingRoles: ["เบส", "กลอง"],
  },
  {
    id: 2,
    title: "แกะเพลง J-Rock / Anime หาคนแจม",
    genre: "J-Rock / Pop",
    studioName: "Groove Box Rehearsal",
    area: "บางแค",
    time: "พรุ่งนี้ 14:00 - 16:00",
    missingRoles: ["กีตาร์", "ร้องนำ"],
  },
]);

const filteredStudios = computed(() => {
  return studios.value.filter((s) => {
    const matchArea =
      selectedArea.value === "all" || s.area === selectedArea.value;
    const matchAvail = !onlyAvailable.value || s.available;
    return matchArea && matchAvail;
  });
});

const filteredParties = computed(() => {
  return parties.value.filter((p) => {
    const matchArea =
      selectedArea.value === "all" || p.area === selectedArea.value;
    const matchRole =
      selectedInstrument.value === "all" ||
      p.missingRoles.includes(selectedInstrument.value);
    return matchArea && matchRole;
  });
});

// ดึงพิกัด GPS จริงจาก Browser
const getLocation = () => {
  if (!navigator.geolocation) {
    locationStatus.value = "เบราว์เซอร์ของคุณไม่รองรับการดึงพิกัด";
    return;
  }
  locationStatus.value = "กำลังค้นหาพิกัดของคุณ...";
  navigator.geolocation.getCurrentPosition(
    (pos) => {
      locationStatus.value = `พบพิกัดปัจจุบันแล้ว (Lat: ${pos.coords.latitude.toFixed(4)}, Lng: ${pos.coords.longitude.toFixed(4)})`;
    },
    () => {
      locationStatus.value =
        "ไม่สามารถเข้าถึงพิกัดได้ (กรุณากดอนุญาต Location บนเบราว์เซอร์)";
    },
  );
};

const joinParty = (partyTitle, role) => {
  alert(
    `ส่งคำขอเข้าร่วมปาร์ตี้ "${partyTitle}" ในตำแหน่ง [${role}] เรียบร้อยแล้ว!`,
  );
};
</script>
