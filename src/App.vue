<template>
  <div class="page">
    <!-- Animated background blobs -->
    <div class="bg-blob blob-1"></div>
    <div class="bg-blob blob-2"></div>
    <div class="bg-blob blob-3"></div>

    <div class="card">
      <!-- Left: Branding Panel -->
      <div class="brand-panel">
        <div class="brand-decor-circle top-circle"></div>
        <div class="brand-decor-circle bottom-circle"></div>

        <div class="brand-content">
          <div class="logo-box">
            <img src="/logo.png" alt="SAIL – Safe AI Lausanne" class="logo-img" />
          </div>
          <h2 class="brand-heading">Advancing<br>AI Safety.</h2>
          <p class="brand-description">
            Join our community in Lausanne. Get the latest research, event invitations, and updates directly to your
            inbox.
          </p>
        </div>

        <!-- Links Section -->
        <div class="brand-links">
          <a href="https://lausanne.aisafety.ch/" target="_blank" rel="noopener noreferrer"
            class="brand-link link-website">
            <div class="link-icon-wrap icon-website">
              <svg class="link-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 12a9 9 0 1 0 18 0 9 9 0 0 0-18 0Z" />
                <path d="M3.6 9h16.8M3.6 15h16.8" />
                <path d="M12 3a15.3 15.3 0 0 1 4 9 15.3 15.3 0 0 1-4 9 15.3 15.3 0 0 1-4-9 15.3 15.3 0 0 1 4-9Z" />
              </svg>
            </div>
            <div class="link-content">
              <span class="link-label">Official Website</span>
              <span class="link-url">lausanne.aisafety.ch</span>
            </div>
            <svg class="link-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H7M17 7v10" />
            </svg>
          </a>

          <!-- EVENT BUTTONS — big and bold -->
          <div class="event-buttons">
            <a href="https://luma.com/4h6b2xnz" target="_blank" rel="noopener noreferrer"
              class="event-btn event-fellowship">
              <div class="event-badge">🎓</div>
              <div class="event-info">
                <span class="event-tag">EVENT</span>
                <span class="event-name">Intro Fellowship</span>
                <span class="event-cta">Sign up on Luma →</span>
              </div>
            </a>
            <a href="https://luma.com/jznoku7k" target="_blank" rel="noopener noreferrer"
              class="event-btn event-reading">
              <div class="event-badge">📖</div>
              <div class="event-info">
                <span class="event-tag">EVENT</span>
                <span class="event-name">Technical Reading Groups</span>
                <span class="event-cta">Sign up on Luma →</span>
              </div>
            </a>
          </div>
        </div>

        <div class="brand-footer">
          &copy; {{ currentYear }} Safe AI Lausanne
        </div>
      </div>

      <!-- Right: Form Panel -->
      <div class="form-panel">
        <div class="form-header">
          <h3 class="form-title">Subscribe to Updates</h3>
          <p class="form-subtitle">Stay in the loop with our monthly newsletter.</p>
        </div>

        <form @submit.prevent="handleSubmit" class="form">
          <div class="form-row">
            <div class="form-group">
              <label for="firstName" class="form-label">First Name</label>
              <input type="text" id="firstName" v-model="firstName" required placeholder="Ada" class="form-input" />
            </div>
            <div class="form-group">
              <label for="lastName" class="form-label">Last Name</label>
              <input type="text" id="lastName" v-model="lastName" required placeholder="Lovelace" class="form-input" />
            </div>
          </div>

          <div class="form-group">
            <label for="email" class="form-label">Email Address</label>
            <input type="email" id="email" v-model="email" required placeholder="ada@example.com" class="form-input" />
          </div>

          <button type="submit" :disabled="loading" class="submit-btn" :class="{ loading: loading }">
            <span class="btn-text">{{ loading ? 'Subscribing...' : 'Join Newsletter' }}</span>
            <svg v-if="loading" class="spinner" viewBox="0 0 24 24" fill="none">
              <circle class="spinner-track" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="spinner-fill" fill="currentColor"
                d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
              </path>
            </svg>
            <svg v-else class="arrow-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path>
            </svg>
          </button>

          <!-- Feedback Message -->
          <transition name="fade">
            <div v-if="message" class="message" :class="messageType">
              <div class="message-inner">
                <svg v-if="messageType === 'success'" class="message-icon" viewBox="0 0 24 24" fill="none"
                  stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <svg v-else class="message-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M12 9v2m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                <span>{{ message }}</span>
              </div>
            </div>
          </transition>
        </form>

        <p class="privacy-note">We respect your privacy. Unsubscribe at any time.</p>
      </div>
    </div>
  </div>
</template>

<script>
import Swal from 'sweetalert2'

export default {
  name: 'App',
  data() {
    return {
      firstName: '',
      lastName: '',
      email: '',
      loading: false,
      message: '',
      messageType: '',
      currentYear: new Date().getFullYear()
    }
  },
  methods: {
    async handleSubmit() {
      const API_KEY = '7E8324ED-3F2F-419E-8C75-7EE68E55196F'
      const LIST_ID = '23895306'

      this.loading = true
      this.message = ''
      this.messageType = ''

      try {
        const response = await fetch(
          `https://clientapi.benchmarkemail.com/Contact/${LIST_ID}/ContactDetails`,
          {
            method: 'POST',
            headers: {
              AuthToken: API_KEY,
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({
              Data: {
                Email: this.email,
                FirstName: this.firstName,
                LastName: this.lastName,
                EmailPerm: 1
              }
            })
          }
        )

        const result = await response.json()

        if (response.ok) {
          this.firstName = ''
          this.lastName = ''
          this.email = ''
          Swal.fire({
            icon: 'success',
            title: 'Welcome aboard! ⛵',
            text: 'You have been successfully subscribed to the SAIL newsletter.',
            confirmButtonColor: '#ED1C24',
            timer: 4000,
            timerProgressBar: true,
            showClass: { popup: 'swal2-show' },
            hideClass: { popup: 'swal2-hide' }
          })
        } else {
          const errorText =
            result.Errors && result.Errors[0]
              ? result.Errors[0].Message
              : 'Could not add you to the list. Please try again.'
          Swal.fire({
            icon: 'error',
            title: 'Oops...',
            text: errorText,
            confirmButtonColor: '#ED1C24'
          })
        }
      } catch (error) {
        console.error('Submission Error:', error)
        Swal.fire({
          icon: 'warning',
          title: 'Network Error',
          html: 'Your browser may have blocked the direct API call (CORS).<br><small>A backend proxy may be needed for production.</small>',
          confirmButtonColor: '#ED1C24'
        })
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style>
/* ===== RESET & BASE ===== */
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --brand-red: #ED1C24;
  --brand-red-hover: #c5171e;
  --brand-dark: #1A1A1A;
  --white: #ffffff;
  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-700: #374151;
  --gray-900: #111827;
  --green-50: #f0fdf4;
  --green-600: #16a34a;
  --green-800: #166534;
  --red-50: #fef2f2;
  --red-800: #991b1b;
  --purple: #7c3aed;
  --purple-hover: #6d28d9;
  --shadow-xl: 0 20px 60px rgba(0, 0, 0, 0.15);
  --radius-xl: 1.25rem;
  --radius-lg: 0.75rem;
}

html {
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: var(--gray-50);
  color: var(--gray-900);
  min-height: 100vh;
}

::selection {
  background: var(--brand-red);
  color: var(--white);
}

/* ===== PAGE LAYOUT ===== */
.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #fdf2f2 0%, #f9fafb 40%, #eef2ff 100%);
}

/* Animated background blobs */
.bg-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.35;
  animation: float 20s ease-in-out infinite;
  pointer-events: none;
}

.blob-1 {
  width: 400px;
  height: 400px;
  background: var(--brand-red);
  top: -100px;
  right: -100px;
}

.blob-2 {
  width: 300px;
  height: 300px;
  background: #8b5cf6;
  bottom: -80px;
  left: -60px;
  animation-delay: -7s;
}

.blob-3 {
  width: 250px;
  height: 250px;
  background: #3b82f6;
  top: 50%;
  left: 50%;
  animation-delay: -14s;
}

@keyframes float {

  0%,
  100% {
    transform: translate(0, 0) scale(1);
  }

  33% {
    transform: translate(30px, -30px) scale(1.05);
  }

  66% {
    transform: translate(-20px, 20px) scale(0.95);
  }
}

/* ===== CARD ===== */
.card {
  max-width: 64rem;
  width: 100%;
  background: var(--white);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-xl);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 1;
}

@media (min-width: 768px) {
  .card {
    flex-direction: row;
  }
}

/* ===== BRAND PANEL (LEFT) ===== */
.brand-panel {
  background: var(--brand-red);
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;
  color: var(--white);
}

@media (min-width: 768px) {
  .brand-panel {
    width: 50%;
    padding: 2.5rem;
  }
}

@media (min-width: 1024px) {
  .brand-panel {
    padding: 3rem;
  }
}

.brand-decor-circle {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
}

.top-circle {
  width: 14rem;
  height: 14rem;
  background: var(--white);
  opacity: 0.08;
  top: -3rem;
  right: -3rem;
}

.bottom-circle {
  width: 10rem;
  height: 10rem;
  background: #000;
  opacity: 0.08;
  bottom: -3rem;
  left: -3rem;
}

.brand-content {
  position: relative;
  z-index: 2;
}

.logo-box {
  margin-bottom: 1.25rem;
  display: inline-block;
}

.logo-img {
  max-width: 140px;
  height: auto;
  display: block;
  border-radius: 0.5rem;
  transition: transform 0.3s ease;
}

@media (min-width: 768px) {
  .logo-img {
    max-width: 160px;
  }
}

.logo-img:hover {
  transform: scale(1.03);
}

.brand-heading {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.6rem;
  font-weight: 700;
  margin-bottom: 0.6rem;
  line-height: 1.2;
}

@media (min-width: 768px) {
  .brand-heading {
    font-size: 1.875rem;
  }
}

.brand-description {
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.85);
  line-height: 1.6;
  margin-bottom: 1rem;
}

/* ===== BRAND LINKS ===== */
.brand-links {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.25);
}

/* === Website link: subtle style === */
.brand-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--white);
  text-decoration: none;
  padding: 0.65rem 0.85rem;
  border-radius: var(--radius-lg);
  background: rgba(255, 255, 255, 0.1);
  border: 1.5px solid rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(6px);
  transition: all 0.3s ease;
}

.brand-link:hover {
  background: rgba(255, 255, 255, 0.22);
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.brand-link:hover .link-arrow {
  transform: translate(2px, -2px);
}

.link-icon-wrap {
  width: 2rem;
  height: 2rem;
  border-radius: 0.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: rgba(255, 255, 255, 0.15);
}

.link-icon {
  width: 1.1rem;
  height: 1.1rem;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.link-content {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 0;
}

.link-label {
  font-size: 0.85rem;
  font-weight: 600;
  line-height: 1.2;
}

.link-url {
  font-size: 0.7rem;
  font-weight: 400;
  opacity: 0.65;
  margin-top: 1px;
}

.link-arrow {
  width: 0.9rem;
  height: 0.9rem;
  flex-shrink: 0;
  opacity: 0.6;
  transition: transform 0.3s ease;
}

/* ===== EVENT BUTTONS — BIG & BOLD ===== */
.event-buttons {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-top: 0.25rem;
}

@media (min-width: 480px) and (max-width: 767px) {
  .event-buttons {
    flex-direction: row;
  }
}

.event-btn {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  text-decoration: none;
  padding: 1rem 1.1rem;
  border-radius: 0.85rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.event-btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(120deg, transparent 40%, rgba(255, 255, 255, 0.12) 50%, transparent 60%);
  transform: translateX(-150%);
  transition: transform 0.6s ease;
}

.event-btn:hover::before {
  transform: translateX(150%);
}

.event-btn:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
}

.event-btn:active {
  transform: translateY(-1px) scale(1.01);
}

/* Fellowship = white card, red text */
.event-fellowship {
  background: var(--white);
  color: var(--brand-red);
  border-color: var(--white);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
}

.event-fellowship:hover {
  background: #fff5f5;
  border-color: #fecaca;
}

.event-fellowship .event-tag {
  color: var(--brand-red);
  background: rgba(237, 28, 36, 0.1);
}

.event-fellowship .event-cta {
  color: var(--brand-red);
}

/* Reading Groups = purple */
.event-reading {
  background: var(--purple);
  color: var(--white);
  border-color: rgba(255, 255, 255, 0.15);
  box-shadow: 0 4px 16px rgba(124, 58, 237, 0.3);
}

.event-reading:hover {
  background: var(--purple-hover);
  box-shadow: 0 10px 30px rgba(124, 58, 237, 0.4);
}

.event-reading .event-tag {
  color: var(--white);
  background: rgba(255, 255, 255, 0.2);
}

.event-reading .event-cta {
  color: rgba(255, 255, 255, 0.9);
}

.event-badge {
  font-size: 1.8rem;
  line-height: 1;
  flex-shrink: 0;
  width: 2.8rem;
  height: 2.8rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 0.65rem;
  background: rgba(0, 0, 0, 0.04);
}

.event-reading .event-badge {
  background: rgba(255, 255, 255, 0.12);
}

.event-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
  min-width: 0;
}

.event-tag {
  font-size: 0.6rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 1px 6px;
  border-radius: 3px;
  width: fit-content;
}

.event-name {
  font-size: 1rem;
  font-weight: 800;
  line-height: 1.25;
}

.event-cta {
  font-size: 0.78rem;
  font-weight: 600;
  opacity: 0.85;
  margin-top: 1px;
}

.brand-footer {
  position: relative;
  z-index: 2;
  font-size: 0.75rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 0.5rem;
}

/* ===== FORM PANEL (RIGHT) ===== */
.form-panel {
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

@media (min-width: 768px) {
  .form-panel {
    width: 50%;
    padding: 2.5rem 3rem;
  }
}

@media (min-width: 1024px) {
  .form-panel {
    padding: 3rem 3.5rem;
  }
}

.form-header {
  margin-bottom: 1.75rem;
}

.form-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--gray-900);
  margin-bottom: 0.35rem;
}

@media (min-width: 768px) {
  .form-title {
    font-size: 1.65rem;
  }
}

.form-subtitle {
  font-size: 0.9rem;
  color: var(--gray-500);
}

/* ===== FORM ===== */
.form {
  display: flex;
  flex-direction: column;
  gap: 1.15rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.15rem;
}

@media (min-width: 480px) {
  .form-row {
    grid-template-columns: 1fr 1fr;
  }
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.form-label {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--gray-700);
}

.form-input {
  font-family: inherit;
  font-size: 0.95rem;
  padding: 0.7rem 0.9rem;
  border: 1.5px solid var(--gray-300);
  border-radius: var(--radius-lg);
  outline: none;
  background: var(--white);
  color: var(--gray-900);
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.form-input::placeholder {
  color: var(--gray-400);
}

.form-input:focus {
  border-color: var(--brand-red);
  box-shadow: 0 0 0 3px rgba(237, 28, 36, 0.12);
}

/* ===== SUBMIT BUTTON ===== */
.submit-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  width: 100%;
  padding: 0.85rem 1.5rem;
  background: var(--brand-red);
  color: var(--white);
  font-family: inherit;
  font-size: 1rem;
  font-weight: 700;
  border: none;
  border-radius: var(--radius-lg);
  cursor: pointer;
  transition: all 0.25s ease;
  position: relative;
  overflow: hidden;
}

.submit-btn::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(120deg, transparent 30%, rgba(255, 255, 255, 0.15) 50%, transparent 70%);
  transform: translateX(-100%);
  transition: transform 0.5s ease;
}

.submit-btn:hover::after {
  transform: translateX(100%);
}

.submit-btn:hover {
  background: var(--brand-red-hover);
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(237, 28, 36, 0.35);
}

.submit-btn:active {
  transform: translateY(0);
}

.submit-btn.loading {
  opacity: 0.75;
  cursor: not-allowed;
}

.submit-btn:disabled {
  cursor: not-allowed;
}

.arrow-icon {
  width: 1.2rem;
  height: 1.2rem;
  transition: transform 0.3s ease;
}

.submit-btn:hover .arrow-icon {
  transform: translateX(4px);
}

/* Spinner */
.spinner {
  width: 1.2rem;
  height: 1.2rem;
  animation: spin 1s linear infinite;
}

.spinner-track {
  opacity: 0.25;
}

.spinner-fill {
  opacity: 0.75;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* ===== MESSAGE ===== */
.message {
  padding: 0.85rem;
  border-radius: var(--radius-lg);
  font-size: 0.85rem;
  font-weight: 500;
  border: 1px solid;
}

.message-inner {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.message-icon {
  width: 1.15rem;
  height: 1.15rem;
  flex-shrink: 0;
}

.message.success {
  background: var(--green-50);
  color: var(--green-800);
  border-color: #bbf7d0;
}

.message.success .message-icon {
  color: var(--green-600);
}

.message.error {
  background: var(--red-50);
  color: var(--red-800);
  border-color: #fecaca;
}

.message.error .message-icon {
  color: var(--red-800);
}

/* ===== FADE TRANSITION ===== */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

/* ===== PRIVACY NOTE ===== */
.privacy-note {
  margin-top: 1.25rem;
  text-align: center;
  font-size: 0.72rem;
  color: var(--gray-400);
}

/* ===== MOBILE RESPONSIVE ===== */
@media (max-width: 767px) {
  .page {
    padding: 0.75rem;
    align-items: flex-start;
    padding-top: 1.5rem;
  }

  .card {
    border-radius: 1rem;
  }

  .brand-panel {
    padding: 1.75rem 1.25rem 1.5rem;
  }

  .brand-heading {
    font-size: 1.4rem;
  }

  .brand-description {
    font-size: 0.88rem;
    margin-bottom: 0.75rem;
  }

  .form-panel {
    padding: 1.75rem 1.25rem;
  }

  .form-title {
    font-size: 1.35rem;
  }

  .event-btn {
    padding: 0.85rem 0.9rem;
  }

  .event-name {
    font-size: 0.92rem;
  }
}

/* large screens */
@media (min-width: 1200px) {
  .card {
    max-width: 68rem;
  }

  .event-buttons {
    flex-direction: row;
  }

  .event-btn {
    flex: 1;
    flex-direction: column;
    text-align: center;
    padding: 1.2rem 0.8rem;
    gap: 0.5rem;
  }

  .event-info {
    align-items: center;
  }

  .event-badge {
    width: 3rem;
    height: 3rem;
    font-size: 2rem;
  }
}
</style>
