/* Fade-in up animation for project cards */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Apply to cards */
.project-card {
  animation: fadeInUp 0.6s ease-out both;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: var(--shadow-strong);
}

/* Overlay + label */
.project-card__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(15, 23, 42, 0.7),
    rgba(15, 23, 42, 0.1)
  );
}

.project-card__label {
  position: absolute;
  left: var(--spacing-md);
  bottom: var(--spacing-md);
  padding: 0.35rem 0.8rem;
  border-radius: var(--radius-pill);
  background: rgba(255, 255, 255, 0.92);
  color: var(--color-secondary);
  font-size: 0.8rem;
  font-weight: 600;
}

.project-card__label--featured {
  background: linear-gradient(135deg, var(--color-accent), #ffb703);
  color: #ffffff;
}

/* Smooth transitions for theme change */
body.theme,
.header,
.section,
.internship-card,
.skill-category,
.contact,
.footer {
  transition: background-color 0.3s ease, color 0.3s ease,
    border-color 0.3s ease;
}

/* Smooth scroll behavior already in main.css */
