<script setup lang="ts">
import { ref } from "vue";
import SiteIcon from "./components/SiteIcon.vue";

const menuOpen = ref(false);
const menuButton = ref<HTMLButtonElement>();
const github = "https://github.com/sammylwm";
const telegram = "https://t.me/lednevf";
const sections = {
  about: "Обо мне",
  skills: "Навыки",
  projects: "Проекты",
  contacts: "Контакты",
};
const skills = [
  {
    title: "Бэкенд",
    icon: "code",
    tools: [
      "Python",
      "FastAPI",
      "Django REST Framework",
      "aiogram",
      "Pydantic",
      "SQLAlchemy",
      "PostgreSQL",
      "Redis",
    ],
  },
  {
    title: "Инфраструктура",
    icon: "server",
    tools: [
      "Arch Linux",
      "Ubuntu",
      "Docker Compose",
      "Nginx",
      "SSH",
      "systemd",
      "Bash",
      "GitHub Actions",
    ],
  },
  {
    title: "Приложения",
    icon: "phone",
    tools: ["Flutter", "Dart", "Firebase Authentication", "Cloud Firestore"],
  },
] as const;
const projects = [
  {
    title: "Polytech Plan API",
    icon: "code",
    text: "Сервис для студентов Московского Политеха. Приводит расписание к единому формату, находит ближайшие пары и извлекает сроки сдачи из текста заданий.",
    stack: "FastAPI · PostgreSQL · Docker",
    link: github + "/polytech_plan_api",
  },
  {
    title: "Бот Polytech Plan",
    icon: "bot",
    text: "Telegram-бот показывает расписание на день или неделю и напоминает о дедлайнах. Студенты могут добавить задание для всей группы, отправив текст, фото или документ.",
    stack: "Python · aiogram · SQLAlchemy",
  },
  {
    title: "Birthday Calendar",
    icon: "calendar",
    text: "Приложение для хранения дней рождения. У каждого пользователя свой календарь. Даты хранятся отдельно от времени и не сдвигаются при смене часового пояса.",
    stack: "Flutter · Dart · Firebase",
  },
] as const;
</script>

<template>
  <header
    id="top"
    @keydown.esc="
      menuOpen = false;
      menuButton?.focus();
    "
  >
    <div class="wrap bar">
      <a class="brand" href="#top" @click="menuOpen = false"
        ><img src="/alien.svg" alt="" width="34" height="29" />lednev<span
          >.dev</span
        ></a
      >
      <nav id="nav" :class="{ open: menuOpen }" aria-label="Разделы сайта">
        <a
          v-for="(label, id) in sections"
          :key="id"
          :href="'#' + id"
          @click="menuOpen = false"
          >{{ label }}</a
        >
      </nav>
      <a class="btn git" :href="github" target="_blank" rel="noopener"
        ><SiteIcon name="github" />GitHub<SiteIcon name="external"
      /></a>
      <button
        ref="menuButton"
        class="menu"
        aria-label="Меню"
        aria-controls="nav"
        :aria-expanded="menuOpen"
        @click="menuOpen = !menuOpen"
      >
        <SiteIcon :name="menuOpen ? 'close' : 'menu'" />
      </button>
    </div>
  </header>

  <main>
    <section class="hero" @click="menuOpen = false">
      <div class="wrap">
        <p class="status">Открыт к работе</p>
        <h1>Феодосий Леднев</h1>
        <p class="role">Python-разработчик<span aria-hidden="true">_</span></p>
        <p class="lead">
          Разрабатываю API и Telegram-ботов на Python, создаю приложения на
          Flutter и администрирую Linux-серверы.
        </p>
        <div class="actions">
          <a class="btn primary" :href="telegram" target="_blank" rel="noopener"
            ><SiteIcon name="telegram" />Написать в Telegram</a
          >
          <a class="btn" href="#projects"
            >Мои проекты<SiteIcon name="down"
          /></a>
        </div>
      </div>
    </section>
    <div class="wrap">
      <section id="about">
        <div>
          <h2>{{ sections.about }}</h2>
          <p>
            Я студент первого курса Московского Политеха. Изучаю
            программирование больше пяти лет. Сейчас сосредоточен на бэкенде и
            автоматизации.
          </p>
          <p>
            На своём Linux-сервере запускаю приложения, ботов и базы данных.
            Настраиваю HTTPS, резервное копирование и автоматическое
            развёртывание через GitHub Actions.
          </p>
          <p class="location"><SiteIcon name="location" />Москва, Россия</p>
        </div>
        <div class="panel education">
          <h3><SiteIcon name="education" />Образование</h3>
          <ul>
            <li>
              <span>2026 - 2030</span
              ><strong>Московский Политех</strong>Программирование электронных
              устройств и систем
            </li>
            <li><span>Выпуск 2026</span><strong>Варницкая гимназия</strong></li>
          </ul>
        </div>
      </section>
      <section id="skills">
        <h2>{{ sections.skills }}</h2>
        <div class="grid">
          <div v-for="skill in skills" :key="skill.title">
            <h3><SiteIcon :name="skill.icon" />{{ skill.title }}</h3>
            <ul class="tags">
              <li v-for="tool in skill.tools" :key="tool">{{ tool }}</li>
            </ul>
          </div>
        </div>
      </section>
      <section id="projects">
        <h2>{{ sections.projects }}</h2>
        <div class="grid">
          <article
            v-for="project in projects"
            :key="project.title"
            class="panel"
          >
            <SiteIcon :name="project.icon" />
            <h3>{{ project.title }}</h3>
            <p>{{ project.text }}</p>
            <small>{{ project.stack }}</small>
            <a
              v-if="'link' in project"
              :href="project.link"
              target="_blank"
              rel="noopener"
              class="repo"
              >Код на GitHub<SiteIcon name="external"
            /></a>
          </article>
        </div>
      </section>
      <section id="contacts">
        <h2>{{ sections.contacts }}</h2>
        <p>
          Открыт к стажировкам и проектной работе. Для связи напишите мне в
          Telegram.
        </p>
        <div class="actions">
          <a class="btn primary" :href="telegram"
            ><SiteIcon name="telegram" />@lednevf</a
          >
          <a class="btn" :href="github"><SiteIcon name="github" />sammylwm</a>
          <a class="btn" href="mailto:lednevdosa@gmail.com"
            ><SiteIcon name="mail" />lednevdosa@gmail.com</a
          >
        </div>
      </section>
    </div>
  </main>
  <footer class="wrap">
    © {{ new Date().getFullYear() }} Феодосий Леднев
    <a href="#top">Наверх<SiteIcon name="up" /></a>
  </footer>
</template>
