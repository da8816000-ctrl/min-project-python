# min-project-python
Deliverix is a lightweight Python-based CLI (Command Line Interface) application that simulates an online food delivery system. It allows users to browse menus from top restaurants like McDonald's and KFC, check meal prices, and manage a virtual shopping cart to calculate the total order cost.

Key Features:

Restaurant Browsing: Navigate through specific restaurant menus (Mac & KFC).

Order Management: Easily add items to the cart or retreat from a selection.

Real-time Totaling: Automatically calculates and updates the total price of the order.

User-Friendly Interface: Intuitive terminal-based interaction.

Technical Details 
Language: Python 3.x

Libraries used: time (for simulation delays).

Data Structures: Lists (for menus) and Dictionaries (for product prices).

Sure! Here is a professional and complete technical summary of your project in English, perfectly formatted for your GitHub README file:Project: Deliverix CLIDescriptionDeliverix is a terminal-based food delivery simulation developed using Python. The application provides an interactive Command Line Interface (CLI) where users can navigate through popular restaurant menus, specifically McDonald's (Mac) and KFC. The system handles the entire ordering flow, from browsing specific meals and viewing real-time pricing to managing a shopping cart and calculating the final total.FeaturesAutomated Menu Navigation: Seamlessly switches between different restaurant databases based on user input.Dynamic Cart Management: Users can add items to their order, view the current subtotal, or retreat from a selection.Real-time Price Calculation: Features a centralized pricing engine that tracks and updates the total cost instantly.User Feedback System: Includes simulated processing delays and clear status messages (e.g., "added", "cancelled") for an enhanced user experience.Tools and Technologies Used1. Core LanguagePython 3.x: The primary programming language used to build the logic and structure of the application.2. Standard Librariestime Module: Utilized to implement time.sleep() functions, creating realistic pauses during the execution to simulate server processing and data retrieval.3. Data StructuresLists: Used to categorize and display restaurant names and their corresponding meal options.Dictionaries (Hash Maps): Employed to store product-price pairs, allowing for $O(1)$ time complexity when retrieving the cost of a specific meal.4. Programming LogicInfinite Control Loops (while True): Ensures the program remains active, allowing users to place multiple orders in a single session without a manual restart.Conditional Flow Control (if-elif-else): Directs the application logic based on user strings to handle navigation, searching, and checkout procedures.How to UseRun the script in any Python environment.Type the name of the restaurant (e.g., mac or kfc) to see the menu.Type the name of the meal to see its price.Type add to put the item in your cart or retreat to go back.Type complet to finish the transaction and see your total price.
