Cat Café Image Modal Gallery

A responsive, interactive gallery for a Cat Café website with smooth zoom-in opening and fade-out closing animations using jQuery. Each image has a caption, and the modal supports keyboard and click interactions.

Features

Responsive card layout: Cat items display in flexible rows.

Click-to-zoom modal: Clicking any cat image opens a modal with zoom-in animation.

Image captions: Display descriptive captions for each item.

Smooth fade-out close: Closing the modal fades it out smoothly.

Keyboard support: Press Escape to close the modal.

Click outside to close: Clicking the backdrop also closes the modal.

Scroll locking: Background scroll is disabled while modal is open.

Installation / Usage

Included jQuery in your project:

<script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>


Added HTML structure for the modal:

<div id="img-modal" class="img-modal" aria-hidden="true">
  <div class="img-modal-backdrop">
    <div class="img-modal-content">
      <button class="img-modal-close" aria-label="Закрыть">✕</button>
      <img src="" alt="" class="img-modal-image">
      <p class="img-modal-caption"></p>
    </div>
  </div>
</div>


Wraped cat cards with buttons or clickable images using the .cat-thumb class and add data-src, data-alt, and data-caption attributes:

<button class="cat-thumb" data-src="images/cat1.jpg" data-alt="Cat 1" data-caption="Fluffy kitten">
  <img src="images/cat1.jpg" alt="Cat 1" class="cat-img">
</button>


Included the CSS for layout, modal styling, and zoom-in animation.

Included the jQuery script for opening and closing the modal with smooth animations.

Customization

Adjust .img-modal-content max-width / max-height for different screen sizes.

Change zoom-in animation duration in CSS @keyframes zoomIn.

Modified fade-in / fade-out speed by changing .fadeIn() / .fadeOut() duration in the script.

Updated card styles (.cat-card) for color, shadow, or spacing.

Browser Support

Modern browsers: Chrome, Firefox, Edge, Safari.

Requires jQuery 3.x or later.
