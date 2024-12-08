<html>
<body>
<!--StartFragment--><h2>Container Component</h2><h3>Overview</h3><p>The <code>Container</code> component is a React functional component that fetches and displays menu items based on provided main and side list IDs, as well as a size type associated with a container. It leverages <strong>tRPC</strong> for data fetching, <strong>TypeScript</strong> for type safety, and <strong>Tailwind CSS</strong> for styling. Additionally, it includes functionality to reorder items by adding a combo to the cart.</p><h3>Props</h3><p>The <code>Container</code> component accepts the following props:</p>

Props
The Container component accepts the following props:

* mainList (number[]):
An array of IDs representing the main menu items.

* sideList (number[]):
An array of IDs representing the side menu items.

* sizeId (number):
The ID representing the size type associated with the container.

* addComboToCart ((comboName: string, comboItems: Record<string, { id: number; name: string }[]>) => void):
A function to add the selected combo to the cart, accepting a combo name and a record of combo items.

<h4>Type Definitions</h4><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">typescript</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-typescript">{
  <span class="hljs-attr">addComboToCart</span>: <span class="hljs-function">(<span class="hljs-params">
    comboName: <span class="hljs-built_in">string</span>,
    comboItems: Record&lt;<span class="hljs-built_in">string</span>, { id: <span class="hljs-built_in">number</span>; name: <span class="hljs-built_in">string</span> }[]&gt;
  </span>) =&gt;</span> <span class="hljs-built_in">void</span>;
}
</code></div></div></pre><h3>Dependencies</h3><ul><li><strong>React</strong>: For building the component.</li><li><strong>TypeScript</strong>: Provides type safety.</li><li><strong>tRPC</strong>: For type-safe API data fetching.</li><li><strong>Tailwind CSS</strong>: For styling the component.</li><li><strong>Container Component</strong>: To display individual containers within each order.</li></ul><h3>Usage</h3><p>To use the <code>PreviousOrders</code> component, import it into your React application and provide the required <code>addComboToCart</code> prop. Ensure that the tRPC API endpoint (<code>orders.getLatestOrdersByCustomer</code>) is correctly set up and that Tailwind CSS is configured in your project.</p><h3>Code Structure</h3><h4>Imports</h4><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">javascript</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-javascript"><span class="hljs-keyword">import</span> <span class="hljs-title class_">React</span> <span class="hljs-keyword">from</span> <span class="hljs-string">'react'</span>;
<span class="hljs-keyword">import</span> { api } <span class="hljs-keyword">from</span> <span class="hljs-string">'~/trpc/react'</span>;
<span class="hljs-keyword">import</span> <span class="hljs-title class_">Container</span> <span class="hljs-keyword">from</span> <span class="hljs-string">'./Container'</span>;
</code></div></div></pre><ul><li><strong><code>React</code></strong>: Essential for creating React components.</li><li><strong><code>api</code></strong>: Imports the tRPC hooks for data fetching.</li><li><strong><code>Container</code></strong>: Imports the <code>Container</code> component for displaying individual containers within orders.</li></ul><h4>Component Definition</h4><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">typescript</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-typescript"><span class="hljs-keyword">export</span> <span class="hljs-keyword">default</span> <span class="hljs-keyword">function</span> <span class="hljs-title function_">PreviousOrders</span>(<span class="hljs-params">{
  addComboToCart,
}: {
  addComboToCart: (
    comboName: <span class="hljs-built_in">string</span>,
    comboItems: Record&lt;<span class="hljs-built_in">string</span>, { id: <span class="hljs-built_in">number</span>; name: <span class="hljs-built_in">string</span> }[]&gt;
  ) =&gt; <span class="hljs-built_in">void</span>;
}</span>) {
  <span class="hljs-keyword">const</span> { <span class="hljs-attr">data</span>: orders } = api.<span class="hljs-property">orders</span>.<span class="hljs-property">getLatestOrdersByCustomer</span>.<span class="hljs-title function_">useQuery</span>(<span class="hljs-number">1</span>);

  <span class="hljs-keyword">return</span> (
    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"h-full flex flex-col bg-gray-100 p-6"</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"flex-1 overflow-y-auto space-y-6"</span>&gt;</span>
        {orders?.map((order) =&gt; (
          <span class="hljs-tag">&lt;<span class="hljs-name">div</span>
            <span class="hljs-attr">key</span>=<span class="hljs-string">{order?.orderId}</span>
            <span class="hljs-attr">className</span>=<span class="hljs-string">"bg-white p-6 rounded-lg shadow-lg hover:shadow-xl transition-shadow"</span>
          &gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"flex justify-between items-center"</span>&gt;</span>
              <span class="hljs-tag">&lt;<span class="hljs-name">div</span>&gt;</span>
                <span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"text-xl font-semibold text-gray-700"</span>&gt;</span>
                  Order on {order?.timestamp ? new Date(order.timestamp).toLocaleDateString() : 'Unknown Date'}
                <span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span>
              <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
              <span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"text-right"</span>&gt;</span>
                <span class="hljs-tag">&lt;<span class="hljs-name">p</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"text-2xl font-bold text-gray-800"</span>&gt;</span>${order?.total}<span class="hljs-tag">&lt;/<span class="hljs-name">p</span>&gt;</span>
              <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
            <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"mt-4 space-y-2"</span>&gt;</span>
              {order.containers.map((eachContainer, index) =&gt; (
                <span class="hljs-tag">&lt;<span class="hljs-name">Container</span>
                  <span class="hljs-attr">key</span>=<span class="hljs-string">{eachContainer.containerId</span> || <span class="hljs-attr">index</span>}
                  <span class="hljs-attr">mainList</span>=<span class="hljs-string">{eachContainer.mainIds}</span>
                  <span class="hljs-attr">sideList</span>=<span class="hljs-string">{eachContainer.sideIds}</span>
                  <span class="hljs-attr">sizeId</span>=<span class="hljs-string">{eachContainer.sizeId}</span>
                  <span class="hljs-attr">addComboToCart</span>=<span class="hljs-string">{addComboToCart}</span>
                /&gt;</span>
              ))}
            <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
          <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
        ))}
      <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
    <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span>
  );
}
</code></div></div></pre><h4>Key Sections</h4><ol><li><p><strong>Data Fetching</strong>:</p><ul><li><strong>Latest Orders</strong>: Fetched using <code>api.orders.getLatestOrdersByCustomer.useQuery(1)</code>, where <code>1</code> represents the customer ID. Replace with dynamic customer IDs as needed.</li></ul></li><li><p><strong>Rendering</strong>:</p><ul><li><strong>Order Container</strong>: Each order is displayed within a styled <code>div</code>, showing the order date and total amount.</li><li><strong>Containers within Orders</strong>: Uses the <code>Container</code> component to display each container's details within the order.</li></ul></li><li><p><strong>Styling</strong>:</p><ul><li>Utilizes Tailwind CSS classes for layout, spacing, and styling.</li></ul></li></ol><h3>Example</h3><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">jsx</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-jsx"><span class="hljs-keyword">import</span> <span class="hljs-title class_">PreviousOrders</span> <span class="hljs-keyword">from</span> <span class="hljs-string">'./path/to/PreviousOrders'</span>;

<span class="hljs-keyword">function</span> <span class="hljs-title function_">App</span>(<span class="hljs-params"></span>) {
  <span class="hljs-keyword">const</span> <span class="hljs-title function_">addComboToCart</span> = (<span class="hljs-params">comboName, comboItems</span>) =&gt; {
    <span class="hljs-comment">// Implementation to add the combo to the cart</span>
    <span class="hljs-variable language_">console</span>.<span class="hljs-title function_">log</span>(<span class="hljs-string">`Adding combo: <span class="hljs-subst">${comboName}</span>`</span>, comboItems);
  };

  <span class="hljs-keyword">return</span> (
    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">className</span>=<span class="hljs-string">"app-container"</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-name">PreviousOrders</span> <span class="hljs-attr">addComboToCart</span>=<span class="hljs-string">{addComboToCart}</span> /&gt;</span>
    <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span></span>
  );
}

<span class="hljs-keyword">export</span> <span class="hljs-keyword">default</span> <span class="hljs-title class_">App</span>;
</code></div></div></pre><h4>Expected Behavior</h4><p>Assuming the tRPC API is set up and returns the following data for customer with ID <code>1</code>:</p><ul><li><strong>Orders</strong>:<ul><li><strong>Order 1</strong>:<ul><li><strong>Order ID</strong>: 101</li><li><strong>Timestamp</strong>: <code>2023-08-15T12:34:56Z</code></li><li><strong>Total</strong>: <code>$45.00</code></li><li><strong>Containers</strong>:<ul><li><strong>Container 1</strong>:<ul><li><strong>Container ID</strong>: 201</li><li><strong>Main IDs</strong>: <code>[1, 2]</code></li><li><strong>Side IDs</strong>: <code>[3]</code></li><li><strong>Size ID</strong>: <code>10</code></li></ul></li><li><strong>Container 2</strong>:<ul><li><strong>Container ID</strong>: 202</li><li><strong>Main IDs</strong>: <code>[4]</code></li><li><strong>Side IDs</strong>: <code>[5, 6]</code></li><li><strong>Size ID</strong>: <code>11</code></li></ul></li></ul></li></ul></li></ul></li></ul><p>The rendered component would display:</p><ul><li><strong>Order Details</strong>:<ul><li><strong>Date</strong>: "Order on 8/15/2023"</li><li><strong>Total</strong>: "$45.00"</li></ul></li><li><strong>Containers</strong>:<ul><li><strong>Container 1</strong>: Displays size name and associated main and side menu items with a "Reorder" button.</li><li><strong>Container 2</strong>: Similarly displays size name and associated items with a "Reorder" button.</li></ul></li></ul><p>Clicking the "Reorder" button on any container would trigger the <code>addComboToCart</code> function with the appropriate combo details.</p><!--EndFragment-->
</body>
</html>