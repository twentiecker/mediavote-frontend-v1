<script setup>
import { onMounted } from "vue";
import { dataEvents } from "./data/events";

onMounted(() => {
  const cards = document.querySelectorAll(".feature-card");

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const delay = entry.target.dataset.delay;

          setTimeout(() => {
            entry.target.classList.add("animate-fade-down");
            entry.target.classList.remove("opacity-0");
          }, delay);

          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.2 },
  );

  cards.forEach((card) => observer.observe(card));
});
</script>

<template>
  <div
    class="animate-enter fade-in-10 slide-in-from-t-8 animate-duration-1000 h-[50rem] lg:h-[44rem] relative"
  >
    <Image
      src="/hero-image.png"
      class="w-full h-full object-cover absolute inset-0 -z-2"
      alt="Image"
    />
    <div class="mx-7 px-11">
      <div
        class="h-[50rem] lg:h-[44rem] relative overflow-hidden rounded-3xl lg:rounded-4xl shadow-black-card flex flex-col"
      >
        <nav
          class="flex items-center relative z-[99999] justify-between py-6 w-[calc(100%-3rem)] max-h-[75px] mx-auto border-b border-white/10 border-dashed"
        >
          <div class="flex items-center gap-1">
            <Image src="/logo.png" class="w-[3rem]" alt="Image" />
            <span class="font-semibold">Mediavote.id</span>
          </div>
          <ul class="flex gap-8 text-[0.875rem]">
            <li>Home</li>
            <li>Event</li>
            <li>About</li>
          </ul>
          <div class="flex gap-2">
            <Button
              label="Sign In"
              size="small"
              rounded
              raised
              :pt="{
                root: '!bg-[#c69366] !border-0 h-9 w-23',
                label: '!font-semibold !text-white',
              }"
            />
            <Button
              label="Sign Up"
              size="small"
              rounded
              raised
              :pt="{
                root: '!bg-white !border-0 h-9 w-23',
                label: '!font-semibold',
              }"
            />
          </div>
        </nav>
        <div class="flex-1 flex flex-col justify-between">
          <div class="mt-10 lg:mt-20 lg:ml-20 px-6 lg:px-0">
            <Chip
              label="#VoteYourWay"
              :pt="{
                root: '!bg-transparent !rounded-full border-1 h-9',
              }"
            />
            <h1
              class="text-4xl lg:text-6xl max-w-2xl !leading-tight font-semibold"
            >
              Voting Digital Tanpa Ribet
            </h1>
            <p
              class="mt-6 description max-w-[40rem] text-white/72 lg:text-[0.875rem] text-lg"
            >
              Digitalisasi proses voting untuk komunitas, organisasi, maupun
              kompetisi. Akses dari mana saja dengan sistem yang cepat, aman,
              dan hasil yang bisa dipantau secara langsung.
            </p>
            <div class="mt-8 flex items-center gap-3">
              <Button
                label="Get Started"
                size="small"
                rounded
                :pt="{
                  root: '!bg-white !border-0 h-9 w-28',
                  label: '!font-semibold',
                }"
              />
              <Button
                label="Explore"
                size="small"
                outlined
                rounded
                :pt="{
                  root: '!bg-transparent !border-white h-9 w-28',
                  label: '!font-semibold text-white',
                }"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="relative mt-46 mx-28 px-44">
    <div
      class="h-[40rem] absolute left-2 right-2 rounded-4xl shadow-black-card overflow-hidden"
    >
      <div
        class="absolute inset-0 -z-1 bg-[linear-gradient(180deg,rgba(0,0,0,0.10)_0%,rgba(0,0,0,0.48)_50%,rgba(0,0,0,0.10)_100%)]"
      ></div>
      <Image
        src="/vote-image.png"
        class="object-cover -z-2 left-0 absolute w-full h-full"
        alt="Image"
      />
    </div>
    <div class="pt-20">
      <div class="max-w-lg sm:mx-auto mx-10">
        <h1 class="text-3xl lg:text-[2.625rem] font-semibold text-surface-0">
          Voting Online Praktis dan Terpercaya
        </h1>
        <p class="mt-6 text-white/72 text-[1.1rem]">
          Platform voting digital untuk berbagai event, kompetisi, dan
          pemilihan. Transparan, real-time, dan bisa diakses dari mana saja.
        </p>
      </div>
      <div
        id="FeatureGrid"
        class="mt-16 relative z-1 max-w-[70rem] grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-px mx-auto shadow-blue-card dark:shadow-black-card dark:bg-surface-800 bg-surface-200 rounded-4xl overflow-hidden"
      >
        <div
          v-for="(event, index) in dataEvents"
          :key="event.id"
          class="feature-card opacity-0 flex flex-col p-8 bg-surface-0 dark:bg-surface-950"
          :data-delay="index * 200"
        >
          <Avatar
            :image="event.imageUrl"
            class="mr-2"
            size="xlarge"
            shape="circle"
          />
          <h4
            class="text-2xl text-surface-950 dark:text-surface-0 font-semibold mt-6"
          >
            {{ event.title }} - {{ event.subtitle }}
          </h4>
          <p class="flex-1 text-surface-500 dark:text-white/64 mt-4">
            Voted: {{ event.amount }}+ times
          </p>
          <p>by {{ event.author }}</p>
          <div class="flex justify-between items-center mt-6">
            <p class="text-[0.875rem]">Event Detail</p>
            <i class="pi pi-arrow-right" style="font-size: 0.875rem"></i>
          </div>
        </div>
      </div>
    </div>
    <div>
      <Image
        src="/vote-below-image1.png"
        class="w-full h-auto max-w-[72rem] mx-auto"
        alt="Image"
      />
    </div>
  </div>
  <!-- <div class="mt-64">
    <div class="max-w-[40rem] mx-auto px-4">
      <h1
        class="text-3xl lg:text-7xl font-semibold text-surface-950 dark:text-surface-0 leading-tight"
      >
        What Our <br />
        Happy Clients Say
      </h1>
      <p class="text-lg lg:text-xl text-surface-500 dark:text-white/64 mt-7">
        Our clients’ satisfaction is our top priority. Hear from those who have
        experienced our exceptional logistics services firsthand. Their feedback
        drives us to continuously improve and innovate.
      </p>
    </div>
    <div class="mt-24 relative">carousel</div>
  </div> -->
  <div class="mt-64 mx-28 flex md:flex-row flex-col gap-16">
    <div class="flex-1">
      <Chip
        label="FAQ"
        :pt="{
          root: '!bg-transparent !rounded-full border-1 h-9',
        }"
      />
      <h1
        class="text-3xl lg:text-[2.625rem] text-surface-950 dark:text-surface-0 font-semibold mt-4 max-w-xl leading-snug"
      >
        Frequently Asked Questions
      </h1>
      <p
        class="text-[1.1rem] text-surface-500 dark:text-white/64 mt-3 max-w-[27rem]"
      >
        Find quick answers to common questions about our SaaS platform.
      </p>
      <div class="card mt-8">
        <Accordion value="0" expandIcon="pi pi-plus" collapseIcon="pi pi-minus">
          <AccordionPanel value="0">
            <AccordionHeader>
              <span class="flex items-center gap-2 w-full">
                <span class="font-bold whitespace-nowrap text-[1.1rem]"
                  >Amy Elsner</span
                >
              </span>
            </AccordionHeader>
            <AccordionContent>
              <p class="m-0">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
                eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut
                enim ad minim veniam, quis nostrud exercitation ullamco laboris
                nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor
                in reprehenderit in voluptate velit esse cillum dolore eu fugiat
                nulla pariatur. Excepteur sint occaecat cupidatat non proident,
                sunt in culpa qui officia deserunt mollit anim id est laborum.
              </p>
            </AccordionContent>
          </AccordionPanel>
          <AccordionPanel value="1">
            <AccordionHeader>
              <span class="flex items-center gap-2 w-full">
                <span class="font-bold whitespace-nowrap text-[1.1rem]"
                  >Onyama Limba</span
                >
              </span>
            </AccordionHeader>
            <AccordionContent>
              <p class="m-0">
                Sed ut perspiciatis unde omnis iste natus error sit voluptatem
                accusantium doloremque laudantium, totam rem aperiam, eaque ipsa
                quae ab illo inventore veritatis et quasi architecto beatae
                vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia
                voluptas sit aspernatur aut odit aut fugit, sed quia
                consequuntur magni dolores eos qui ratione voluptatem sequi
                nesciunt. Consectetur, adipisci velit, sed quia non numquam eius
                modi.
              </p>
            </AccordionContent>
          </AccordionPanel>
          <AccordionPanel value="2">
            <AccordionHeader>
              <span class="flex items-center gap-2 w-full">
                <span class="font-bold whitespace-nowrap text-[1.1rem]"
                  >Ioni Bowcher</span
                >
              </span>
            </AccordionHeader>
            <AccordionContent>
              <p class="m-0">
                At vero eos et accusamus et iusto odio dignissimos ducimus qui
                blanditiis praesentium voluptatum deleniti atque corrupti quos
                dolores et quas molestias excepturi sint occaecati cupiditate
                non provident, similique sunt in culpa qui officia deserunt
                mollitia animi, id est laborum et dolorum fuga. Et harum quidem
                rerum facilis est et expedita distinctio. Nam libero tempore,
                cum soluta nobis est eligendi optio cumque nihil impedit quo
                minus.
              </p>
            </AccordionContent>
          </AccordionPanel>
        </Accordion>
      </div>
    </div>
    <div
      class="w-full md:flex-1 h-[30rem] md:h-[50rem] rounded-4xl overflow-hidden relative shadow-blue-card"
    >
      <Image
        src="https://primefaces.org/cdn/templates/genesis/pages/logistic/faq-image.jpg"
        class="object-cover -z-2 object-right absolute w-full h-full"
        alt="Image"
      />
    </div>
  </div>
</template>
