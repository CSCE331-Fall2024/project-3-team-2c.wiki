# MenuBoard Component Wiki

### Overview
The `MenuBoard` component is a React functional component that displays a visually appealing, static menu board. It organizes menu items into categories such as Sides, Entrees, Appetizers, and Drinks. Each category is presented as a styled card containing individual menu items with their respective names, prices, and images. The component features a fixed background image and employs responsive design principles to ensure optimal display across various screen sizes.

### Key Features
* **Background Image:**  
  Utilizes a fixed background image to enhance the visual appeal of the menu board.

* **Categorized Menu Items:**  
  Organizes menu items into distinct categories (Sides, Entrees, Appetizers, Drinks), each displayed on a separate card.

* **Detailed Menu Items:**  
  Each menu item includes:
  * **Name:** The name of the dish or drink.
  * **Price:** The cost of the item.
  * **Image:** A visual representation of the item.

* **Responsive Design:**  
  Implements flexible styling to ensure that the menu board is properly displayed on different screen sizes and devices.

* **Styled Components:**  
  Applies inline CSS styles for layout, typography, and spacing, ensuring a cohesive and aesthetically pleasing design.

### Usage
```jsx
import MenuBoard from './path/to/MenuBoard';

function App() {
  return (
    <div>
      <MenuBoard />
    </div>
  );
}

export default App;
