<template>
  <div class="app-container">
    <NuxtRouteAnnouncer />
    
    <header class="container header-wrapper">
      <div class="glass-panel header">
        <div class="header-content">
          <div class="logo text-gradient">VIRTUS</div>
          <nav class="nav-links">
            <a href="#" class="nav-link">Shop</a>
            <a href="#" class="nav-link">Collections</a>
            <a href="#" class="nav-link">About</a>
          </nav>
          <button class="btn btn-primary">Cart (0)</button>
        </div>
      </div>
    </header>

    <main class="container hero-section animate-fade-in">
      <div class="hero-content">
        <h1 class="hero-title">
          Experience the <br />
          <span class="text-gradient">Future of Shopping</span>
        </h1>
        <p class="hero-subtitle">
          Discover premium products curated for the modern lifestyle. 
          Elevate your everyday with Virtus.
        </p>
        <div class="hero-actions">
          <button class="btn btn-primary">Start Exploring</button>
          <button class="btn glass-panel" style="margin-left: 1rem; color: var(--color-text);">Learn More</button>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  background: radial-gradient(circle at top right, rgba(59, 130, 246, 0.15), transparent 40%),
              radial-gradient(circle at bottom left, rgba(139, 92, 246, 0.15), transparent 40%);
}

.header-wrapper {
  padding-top: 1.5rem;
  position: sticky;
  top: 0;
  z-index: 100;
}

.header {
  padding: 0.75rem 2rem;
  border-radius: 1rem;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.05em;
}

.nav-links {
  display: flex;
  gap: 2rem;
}

.nav-link {
  font-weight: 500;
  opacity: 0.8;
  font-size: 0.95rem;
}

.nav-link:hover {
  opacity: 1;
  color: var(--color-primary);
}

.hero-section {
  display: flex;
  align-items: center;
  min-height: 80vh;
  padding-top: 2rem;
}

.hero-title {
  font-size: 4.5rem;
  line-height: 1.1;
  margin-bottom: 1.5rem;
  letter-spacing: -0.03em;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: var(--color-text-muted);
  max-width: 600px;
  margin-bottom: 2.5rem;
  line-height: 1.7;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
  }
  
  .nav-links {
    display: none;
  }
}
</style>
