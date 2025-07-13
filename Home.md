<h1>Sam Porter Bridges Cargo Optimizer - GitHub Wiki</h1>

<h2>Overview</h2>

<p>The <strong>Sam Porter Bridges Cargo Optimizer</strong> is a web-based tool designed to help Death Stranding players optimize their cargo loads using authentic game mechanics. The application implements multiple optimization algorithms and provides detailed cargo management capabilities that mirror the complexity of Kojima Productions' logistics gameplay.</p>

<h2>Features</h2>

<h3>✅ Current Features</h3>

<h4>Core Cargo Management</h4>
<ul>
  <li><strong>Backpack Management</strong>: Add, edit, and remove individual cargo items with weight, size (S/M/L/XL), and priority (1-5)</li>
  <li><strong>Body Slot Management</strong>: Manage cargo on Sam's arms and legs (S items only)</li>
  <li><strong>Real-time Capacity Tracking</strong>: Live updates of weight and space usage</li>
  <li><strong>Authentic Size System</strong>: S=1, M=2, L=4, XL=6 units (matching game mechanics)</li>
</ul>

<h4>Suit System</h4>
<ul>
  <li><strong>Complete Exoskeleton Support</strong>: Power, Speed, All-Terrain skeletons (Levels 1-3)</li>
  <li><strong>Accurate Weight Penalties</strong>: Skeleton weights subtract from carrying capacity</li>
  <li><strong>Slot Restrictions</strong>: Power skeletons disable leg slots</li>
  <li><strong>Suit Change Warnings</strong>: Prevents accidental cargo loss with preservation options</li>
</ul>

<h4>Optimization Algorithms</h4>
<ul>
  <li><strong>Greedy Optimization</strong> (Fast):
    <ul>
      <li>Value/Weight Ratio - Maximum efficiency</li>
      <li>Priority First - Urgent deliveries</li>
      <li>Size Efficiency - Fit more items</li>
    </ul>
  </li>
  <li><strong>Dynamic Programming</strong> (Optimal): Guaranteed mathematically optimal solutions</li>
  <li><strong>Algorithm Comparison</strong>: Side-by-side performance and result analysis</li>
</ul>

<h4>Game Mechanics</h4>
<ul>
  <li><strong>Chiralium Crystal System</strong>: 1000 crystals = 1kg boost (capped at 50kg)</li>
  <li><strong>Safety Buffer System</strong>: User-configurable weight buffer (0.1kg recommended)</li>
  <li><strong>Maximum Weight Capacity Support</strong>: Manual weight capacity input to match Terminal UI</li>
  <li><strong>Gear Weight Offset</strong>: Single input for tools, pouches, boots, etc.</li>
</ul>

<h4>Data Persistence</h4>
<ul>
  <li><strong>Auto-save</strong>: Continuous local storage of current state</li>
  <li><strong>Manual Save Slots</strong>: 3 numbered save slots for different scenarios</li>
  <li><strong>File Export/Import</strong>: Download/upload JSON save files for sharing</li>
  <li><strong>Cross-session Persistence</strong>: Resume work after browser restart</li>
</ul>

<h4>User Experience</h4>
<ul>
  <li><strong>Responsive Design</strong>: Works on desktop and mobile devices</li>
  <li><strong>Death Stranding Theming</strong>: Authentic visual design with background imagery</li>
  <li><strong>Input Validation</strong>: Prevents invalid values and provides helpful feedback</li>
  <li><strong>Performance Metrics</strong>: Algorithm execution time comparison</li>
</ul>

<h3>🚧 Planned Features</h3>

<h4>Advanced Optimization</h4>
<ul>
  <li><strong>Cargo Dropping Analysis</strong>: Suggest what current cargo to drop for better available options</li>
  <li><strong>Full Load Reoptimization</strong>: Treat current cargo as available for complete rebalancing</li>
  <li><strong>Multi-objective Optimization</strong>: Balance weight, size, and priority simultaneously</li>
</ul>

<h4>Enhanced Cargo Management</h4>
<ul>
  <li><strong>Cargo Templates</strong>: Save and load common cargo configurations</li>
  <li><strong>Bulk Import</strong>: CSV import for large cargo lists</li>
  <li><strong>Cargo Categories</strong>: Group items by type (medical, materials, equipment, etc.)</li>
</ul>

<h4>Vehicle Integration</h4>
<ul>
  <li><strong>Truck Cargo Management</strong>: Multi-container optimization</li>
  <li><strong>Motorcycle Support</strong>: Limited cargo optimization</li>
  <li><strong>Floating Carrier</strong>: Additional cargo capacity calculations</li>
  <li><strong>Bridge Link Integration</strong>: Route-based cargo planning</li>
</ul>

<h4>Intelligence Features</h4>
<ul>
  <li><strong>Learning System</strong>: Track user preferences and suggest optimal strategies</li>
  <li><strong>Usage Analytics</strong>: Show which optimization strategies work best</li>
  <li><strong>Cargo History</strong>: Track frequently used items and configurations</li>
</ul>

<h4>Quality of Life</h4>
<ul>
  <li><strong>Cargo Search/Filter</strong>: Find specific items quickly</li>
  <li><strong>Capacity Warnings</strong>: Visual alerts for overloading</li>
  <li><strong>Quick Actions</strong>: One-click cargo management shortcuts</li>
  <li><strong>Keyboard Shortcuts</strong>: Power user efficiency features</li>
</ul>

<h2>Technical Architecture</h2>

<h3>Frontend</h3>
<ul>
  <li><strong>Technology</strong>: Vanilla HTML5, CSS3, JavaScript (ES6+)</li>
  <li><strong>Deployment</strong>: Static web hosting (Bluehost)</li>
  <li><strong>Storage</strong>: Browser localStorage + JSON file export/import</li>
  <li><strong>Responsive</strong>: Flexbox-based layout with mobile support</li>
</ul>

<h3>Algorithms</h3>
<ul>
  <li><strong>Greedy Optimization</strong>: O(n log n) time complexity</li>
  <li><strong>Dynamic Programming</strong>: O(n × weight × size) 3D knapsack solution</li>
  <li><strong>Data Structures</strong>: Efficient cargo tracking with real-time updates</li>
</ul>

<h3>Data Model</h3>
<pre>
// Core data structures
currentBackpackItems: Array<CargoItem>
currentBodySlotItems: Object<SlotName, CargoItem>
suitConfigurations: Object<SuitType, SuitConfig>

// CargoItem interface
{
  id: string,
  name: string,
  weight: number,
  size: number (1|2|4|6),
  priority: number (1-5)
}
</pre>

<h2>Installation & Usage</h2>

<h3>Quick Start</h3>
<ol>
  <li>Navigate to the hosted application URL</li>
  <li>Input your current Porter Grade capacity from the game UI</li>
  <li>Select your equipped suit/skeleton</li>
  <li>Add available cargo items</li>
  <li>Choose optimization strategy and run optimization</li>
  <li>Apply results or compare algorithms</li>
</ol>

<h3>Advanced Usage</h3>
<ul>
  <li><strong>Save Configurations</strong>: Use save slots for different scenarios</li>
  <li><strong>Export Data</strong>: Download JSON files for backup or sharing</li>
  <li><strong>Compare Strategies</strong>: Use comparison mode to see algorithm differences</li>
  <li><strong>Safety Buffers</strong>: Configure weight buffers for safe carrying</li>
</ul>

<h2>Development</h2>

<h3>Code Organization</h3>
<ul>
  <li><strong>Global Variables</strong>: Core data structures</li>
  <li><strong>UI Management</strong>: User interface and interaction functions</li>
  <li><strong>Suit System</strong>: Exoskeleton mechanics and restrictions</li>
  <li><strong>Core Calculations</strong>: Capacity and optimization math</li>
  <li><strong>Optimization Functions</strong>: Algorithm implementations</li>
  <li><strong>Save/Load Functions</strong>: Data persistence</li>
  <li><strong>Input Validation</strong>: User input sanitization</li>
  <li><strong>Event Listeners</strong>: UI interaction handling</li>
</ul>

<h3>Contributing</h3>
<p>The project welcomes contributions that improve accuracy to Death Stranding mechanics or enhance user experience. Key areas for contribution:</p>
<ul>
  <li>Game mechanic verification against official sources</li>
  <li>Algorithm optimization and performance improvements</li>
  <li>UI/UX enhancements</li>
  <li>Mobile responsiveness improvements</li>
  <li>Additional Death Stranding features</li>
</ul>

<h3>Testing</h3>
<ul>
  <li><strong>User Testing</strong>: Regular feedback from Death Stranding players</li>
  <li><strong>Mechanic Verification</strong>: Cross-reference with <a href="https://mikefay.info/wiki/index.php?title=Game-Death-Stranding-Loads">Mike Fay's Death Stranding Wiki</a></li>
  <li><strong>Algorithm Testing</strong>: Verify optimization results against known scenarios</li>
</ul>

<h2>Roadmap</h2>

<h3>Phase 1: Core Optimization (✅ Complete)</h3>
<ul>
  <li>Basic cargo management</li>
  <li>Greedy and dynamic programming algorithms</li>
  <li>Suit system integration</li>
  <li>Save/load functionality</li>
</ul>

<h3>Phase 2: Advanced Features (🚧 In Progress)</h3>
<ul>
  <li>Cargo dropping optimization</li>
  <li>Enhanced user experience</li>
  <li>Performance optimizations</li>
</ul>

<h3>Phase 3: Vehicle Integration (📋 Planned)</h3>
<ul>
  <li>Multi-vehicle cargo management</li>
  <li>Route-based optimization</li>
  <li>Complex logistics scenarios</li>
</ul>

<h3>Phase 4: Intelligence & Analytics (🔮 Future)</h3>
<ul>
  <li>Machine learning preferences</li>
  <li>Advanced analytics</li>
  <li>Community features</li>
</ul>

<h2>License & Credits</h2>

<h3>Development Team</h3>
<ul>
  <li><strong>Primary Developer</strong>: Lori Stalter</li>
  <li><strong>Technical Advisor & Algorithm Design</strong>: Boots (Claude AI Assistant) from <a href="https://www.boot.dev/">BOOT.DEV</a></li>
  <li><strong>User Testing & Game Mechanics Consultant</strong>: Matthew Fegely</li>
</ul>

<h3>Inspiration</h3>
<ul>
  <li><strong>Kojima Productions</strong>: Death Stranding game mechanics</li>
  <li><strong>Community</strong>: Death Stranding player feedback and testing</li>
</ul>

<h3>Resources</h3>
<ul>
  <li><strong>Mike Fay's Wiki</strong>: Comprehensive Death Stranding mechanics reference</li>
  <li><strong>Community Testing</strong>: Real player scenarios and feedback</li>
</ul>

<h3>Special Thanks</h3>
<ul>
  <li><strong>Death Stranding Community</strong>: For inspiration and authentic gameplay insights</li>
  <li><strong>Open Source Community</strong>: For algorithm references and best practices</li>
</ul>

<hr>

<p><em>Keep on keeping on! 📦</em></p>