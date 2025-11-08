# Save Background Image Instructions

## Quick Steps

1. **Save the purple nebula image you uploaded** as `nebula-background.jpg`

2. **Place it in this location**:
   ```
   c:\Users\kshet\OneDrive\Pictures\mahostav 567\stack-mahotsav-main (3)\stack-mahotsav-main\mahosthav-frontend\mahosthav-main\public\nebula-background.jpg
   ```

3. **The React app will automatically detect the change** and update the background!

## What I've Already Done

✅ Added CSS class `.bg-nebula` in `src/index.css` to handle the background image
✅ Updated `src/pages/Home.js` to use the nebula background instead of the gradient
✅ Added a subtle overlay for better text readability

## Alternative: Use a Different Image Name

If you want to use a different filename, update this line in `src/index.css`:

```css
.bg-nebula {
  background-image: url('/your-image-name.jpg');  /* Change this */
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
}
```

## After Saving the Image

The React dev server will automatically refresh and you'll see:
- ✨ Your beautiful purple nebula background across the entire Home page
- 🎨 Fixed positioning that stays in place while scrolling
- 📱 Responsive design that covers the entire viewport

Refresh your browser at http://localhost:3000 if needed!
