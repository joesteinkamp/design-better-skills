---
name: perceived-performance
description: Skeleton screens, optimistic UI, progressive loading, and patterns that make interfaces feel faster.
category: performance
related:
  - skills/ui/feedback-and-status.md
  - skills/motion/micro-interactions.md
  - skills/performance/design-for-performance.md
platforms: both
---

# Perceived Performance

> Perceived performance is how fast your interface *feels*, not how fast it actually is. A 2-second load with a skeleton screen feels faster than a 1.5-second load with a spinner. Perception is shaped by feedback, visual progress, and content priority.

## Principles

1. **Show something immediately.** A blank screen for 500ms feels broken. A skeleton screen for 2 seconds feels progressive. Always show structure before content.
2. **Optimistic UI: assume success.** When a user clicks "Like," show the liked state immediately. Rollback if the server rejects it. Most actions succeed.
3. **Progressive loading: important content first.** Load above-the-fold content first. Defer images, comments, and sidebar content.
4. **Never block the UI.** If an operation takes > 100ms, show feedback. If > 1s, show progress. If > 5s, explain why.

---

## Patterns

### Skeleton Screens

Show the layout shape before content loads:

```css
.skeleton {
  background: var(--color-bg-surface-raised);
  border-radius: 0.375rem;
  position: relative;
  overflow: hidden;
}
.skeleton::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  animation: shimmer 1.5s ease-in-out infinite;
}
@keyframes shimmer {
  from { transform: translateX(-100%); }
  to { transform: translateX(100%); }
}

/* Common skeleton shapes */
.skeleton-title { height: 28px; width: 60%; }
.skeleton-text  { height: 16px; width: 100%; }
.skeleton-text-short { height: 16px; width: 40%; }
.skeleton-avatar { width: 40px; height: 40px; border-radius: 50%; }
.skeleton-image { aspect-ratio: 16/9; width: 100%; border-radius: 0.5rem; }
.skeleton-button { height: 40px; width: 120px; border-radius: 0.5rem; }
```

Rules:
- Match skeleton shapes to actual content layout
- Don't show skeletons for < 200ms loads (avoids flash)
- Use `aria-busy="true"` on loading containers

### Optimistic UI

```javascript
// Optimistic update: show result immediately, confirm with server
async function toggleLike(postId) {
  // 1. Immediately update UI
  updateLikeUI(postId, true);

  try {
    // 2. Send to server
    await api.likePost(postId);
    // Success: UI already correct, do nothing
  } catch (error) {
    // 3. Rollback on failure
    updateLikeUI(postId, false);
    showToast('Unable to save. Please try again.');
  }
}
```

Best for:
- Likes, favorites, bookmarks
- Adding items to lists
- Toggling settings
- Sending messages

Not suitable for:
- Payment processing
- Destructive actions
- Actions that need server validation

### Progressive Loading

```html
<!-- Critical content loads first -->
<main>
  <h1>Article Title</h1>               <!-- Immediate -->
  <p class="lede">Opening paragraph</p> <!-- Immediate -->
  
  <div class="article-body">            <!-- Immediate (text) -->
    <p>First paragraphs...</p>
    <img loading="lazy" src="photo.jpg"> <!-- Deferred -->
  </div>
  
  <section class="comments">            <!-- Deferred -->
    <div class="skeleton-block" aria-busy="true">
      Loading comments...
    </div>
  </section>
</main>

<aside>                                  <!-- Deferred -->
  <div class="skeleton-block" aria-busy="true">
    Loading sidebar...
  </div>
</aside>
```

Priority order:
1. Navigation (so users can leave if needed)
2. Primary content (what the user came for)
3. Interactive elements (buttons, forms)
4. Images and media (lazy-load below fold)
5. Secondary content (comments, related, sidebar)
6. Analytics and non-essential scripts

### Blur-Up Image Loading

```css
.image-container {
  position: relative;
  overflow: hidden;
  background-color: var(--color-bg-surface-raised);
}
.image-placeholder {
  /* Tiny base64 thumbnail, blurred */
  filter: blur(20px);
  transform: scale(1.1); /* Cover blur edges */
  transition: opacity 300ms;
}
.image-full {
  position: absolute;
  inset: 0;
  object-fit: cover;
  opacity: 0;
  transition: opacity 300ms;
}
.image-full.loaded {
  opacity: 1;
}
```

### Loading Timing

```javascript
// Don't show loading indicator for fast operations
function withLoadingDelay(promise, delayMs = 200) {
  let showLoading = false;
  const timer = setTimeout(() => {
    showLoading = true;
    showLoadingIndicator();
  }, delayMs);

  return promise.finally(() => {
    clearTimeout(timer);
    if (showLoading) hideLoadingIndicator();
  });
}
```

---

## Anti-Patterns

- **Blank screens while loading** — always show structure (skeleton, placeholder)
- **Spinners for page loads** — skeleton screens are better; spinners are for inline actions
- **Blocking UI during saves** — use optimistic UI for non-critical saves
- **Loading entire page for one piece of data** — partial updates preserve context
- **Flash of loading state** — don't show skeleton/spinner for operations < 200ms

---

## Accessibility Notes

- Loading containers need `aria-busy="true"` while loading
- Skeleton screens need `aria-label` or hidden loading text for screen readers
- Optimistic UI failures must announce the rollback to screen readers
- Lazy-loaded content must be accessible when it appears

---

## Related Skills

- [Feedback & Status](../ui/feedback-and-status.md) — skeleton and spinner implementations
- [Micro-Interactions](../motion/micro-interactions.md) — shimmer and loading animations
- [Design for Performance](design-for-performance.md) — technical performance optimization

---

## Checklist

- [ ] Skeleton screens for content areas (not spinners)
- [ ] Loading delay: no indicator for < 200ms operations
- [ ] Optimistic UI for low-risk actions (likes, toggles, saves)
- [ ] Above-the-fold content loads first
- [ ] Images use `loading="lazy"` below the fold
- [ ] `aria-busy` on loading containers
- [ ] Fast operations don't flash loading states
