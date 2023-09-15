# This is our final design artifact for wireframes, class diagrams, and storyboard, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup):

[Wireframe](https://github.com/nhinguyen0110/einstein-bros-bagel-mobile-app/blob/d9cccaa05d176d6851d9ca9933b5cfee7eca66e4/images/wirefame.pdf)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
Designing a food ordering app for Einstein Bros Bagels involves several essential functions and features to provide a seamless user experience. Here are the key functions that should be included:

1. User Registration and Authentication:
   * Sign-up Page: Allow new users to create accounts by providing necessary information like name, email, and password.
   * Sign-in Page: Provide a secure login system for existing users to access their accounts.
2. Menu Display:
   * Food Menu: Display a comprehensive list of bagel types, sandwiches, salads, and other food items available at Einstein Bros Bagels. Include high-quality images, descriptions, and prices.
   * Drink Menu: Present a menu of beverages, including coffee, tea, and specialty drinks, with detailed information and pricing.
3. Search and Filters:
   * Implement search functionality to allow users to quickly find specific items.
   * Apply filters like category, dietary preferences, and pricing to help users narrow down their choices.
4. Customization Options:
   * Enable users to customize their orders by choosing toppings, spreads, or extras.
   * Provide options for selecting bagel types, sandwich fillings, and portion sizes.
5. Order Cart:
   * Allow users to add items to their shopping cart.
   * Display a summary of the order, including item details, quantities, and prices.
   * Enable users to easily edit or remove items from the cart.
6. Notifications:
   * Send confirmation notifications for successful orders.
   * Provide real-time order status updates, including order preparation and delivery notifications.

# Storyboard
Below is the storyboard indicating user path in placing an order at Einstein Bros Bagel.

[Storyboard](https://github.com/nhinguyen0110/einstein-bros-bagel-mobile-app/blob/d9cccaa05d176d6851d9ca9933b5cfee7eca66e4/images/storyboard.png)

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions
1. Sign-In Page: Adapt the layout to fit smaller screens while maintaining usability, use a single-column layout for mobile, make input fields and buttons larger to accommodate touch interactions, use a hamburger menu or bottom navigation for easy access to other parts of the app, ensure that the keyboard doesn't obscure input fields when users tap on them.
2. Sign-Up Page: Similar to the sign-in page, optimize the layout for mobile screens, and ask for essential information on the sign-up form to reduce user input on small screens.
3. Food Menu and Drink Menu: Implement tabs or a dropdown menu for categories to save screen space, allow users to swipe left or right to navigate between menu categories or items, and use expandable sections for item details, ingredients, and customization options to prevent overcrowding, optimize images for mobile to reduce load times, ensure that prices are visible, even on smaller screens.
4. Order Cart: Use a persistent cart icon that users can easily access from any screen, allow users to swipe items left or right to remove them from the cart, clearly display the total cost of the order, use plus and minus buttons or allow users to tap and edit quantities directly in the cart, show a progress indicator during the order review process.
5. Confirmation Notification: Keep notification messages short and informative, consider using push notifications for order updates and promotions if the user opts in.

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Pages with items added or removed
<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. Sign-In Page:
   * Larger touch-friendly input fields and buttons.
   * Keyboard management to ensure input fields are not obscured.
   * Social media login buttons (if applicable).
   * Remove sidebars or multiple columns for navigation.
   * Excessive text or information that can be condensed.
2. Sign-Up Page:
   * Mobile-optimized validation and error messages.
   * Remove lengthy explanations or unnecessary content.
3. Food and Drink Menu:
   * Tabs or a dropdown menu for categories to save screen space.
   * Swipe gestures for navigation between categories or items.
   * Collapsible sections for item details, ingredients, and customization options.
   * High-quality images optimized for mobile.
   * Responsive pricing display.
   * Remove cluttered design that doesn't fit well on a smaller screen.
4. Order Cart:
   * Floating cart icon accessible from any screen.
   * Swipe-to-remove functionality for items.
   * Clear and prominent total cost display.
   * Easy quantity adjustments using plus and minus buttons or direct editing.
   * Remove complex or non-intuitive cart interaction.
5. Confirmation Notification:
   * Clear and concise notification messages.
   * Remove non-actionable notifications that don't provide value to the user.

No other items were removed from the initial mockup.

***