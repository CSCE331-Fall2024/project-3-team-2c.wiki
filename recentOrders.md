Overview
The Container component is a React functional component designed to fetch and display menu items based on provided main and side list IDs, as well as a size type associated with a container. It leverages tRPC for data fetching, TypeScript for type safety, and Tailwind CSS for styling. Additionally, it includes functionality to reorder items by adding a combo to the cart.

Table of Contents
[Props](https://github.com/CSCE331-Fall2024/project-3-team-2c/wiki/recentOrders/_edit#props)
[Key Features](https://github.com/CSCE331-Fall2024/project-3-team-2c/wiki/recentOrders/_edit#key-features)
[Usage](https://github.com/CSCE331-Fall2024/project-3-team-2c/wiki/recentOrders/_edit#usage)
Props
The Container component accepts the following props:

mainList (number[]):
An array of IDs representing the main menu items.

sideList (number[]):
An array of IDs representing the side menu items.

sizeId (number):
The ID representing the size type associated with the container.

addComboToCart ((comboName: string, comboItems: Record<string, { id: number; name: string }[]>) => void):
A function to add the selected combo to the cart, accepting a combo name and a record of combo items.

Key Features
The Container component offers several key features that enhance its functionality and user experience:

Data Fetching with tRPC:
Utilizes tRPC hooks to asynchronously fetch main and side menu items, as well as the size type based on provided IDs.

Dynamic Rendering:
Displays the size type name and dynamically renders lists of main and side menu items based on fetched data.

Reorder Functionality:
Includes a "Reorder" button that allows users to add the current combo to the cart. The button provides visual feedback during the reordering process.

State Management:
Manages the reordering state using React's useState hook to handle button states and prevent multiple submissions.

Conditional Styling with Tailwind CSS:
Applies Tailwind CSS classes to style the component, ensuring a responsive and visually appealing layout.

Type Safety with TypeScript:
Ensures that all props and data structures adhere to defined TypeScript types, reducing the likelihood of runtime errors.

Usage
To use the Container component, import it into your React application and provide the required props (mainList, sideList, sizeId, and addComboToCart). Ensure that the tRPC API endpoints (menu.getMenuItemsByIds and containers.getSizeFromId) are correctly set up and that Tailwind CSS is configured in your project.

Usage Example
Here's how you might use the Container component within an application:

jsx
Copy code
import Container from './path/to/Container';

function App() {
  const mainMenuIds = [1, 2, 3];
  const sideMenuIds = [4, 5];
  const containerSizeId = 10;

  const addComboToCart = (comboName, comboItems) => {
    // Implementation to add the combo to the cart
    console.log(`Adding combo: ${comboName}`, comboItems);
  };

  return (
    <div>
      <Container
        mainList={mainMenuIds}
        sideList={sideMenuIds}
        sizeId={containerSizeId}
        addComboToCart={addComboToCart}
      />
    </div>
  );
}

export default App;
Reorder Button Behavior
When the "Reorder" button is clicked:

State Update:

isReordering is set to true, disabling the button and changing its appearance.
Combo Preparation:

The size name is adjusted based on specific conditions ("single_item" becomes "item", "bigger_plate" becomes "biggerplate").
Adding to Cart:

The addComboToCart function is invoked with the formatted size name and the mapped main and side menu items.
Feedback Simulation:

After a 2-second delay, isReordering is reset to false, re-enabling the button and reverting its appearance.