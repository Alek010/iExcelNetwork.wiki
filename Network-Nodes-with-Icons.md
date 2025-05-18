It is possible to use icons as nodes representation. The icons are implemented using Vis.js and [Font Awesome](https://fontawesome.com/)

Network Data Tables related to icons are:

![image](https://github.com/user-attachments/assets/091f8f94-3af7-4882-a9ef-d5a6d3fb1428)

## Assigning Icons to Nodes

1. Create table From-To-Icons.The From Icon and To Icon columns share the same dropdown list of available icons. If a value is left empty, the node will be generated with the default icon, which is a circle.

![image](https://github.com/user-attachments/assets/f2940f34-12f8-4376-a1ac-4f68769aee12)

2. Let's add some data.

![image](https://github.com/user-attachments/assets/c8b06b5e-8cae-40fd-94bf-7ab33918dc72)

![image](https://github.com/user-attachments/assets/7fb2833e-d819-47f5-b69c-d9b56de7ce01)

3. What happens if the table has two rows and node ABC is assigned different icons?

![image](https://github.com/user-attachments/assets/26534744-9343-4c0a-a16b-cf5eeb7a8e05)

![image](https://github.com/user-attachments/assets/cfd577d4-422d-4cd9-9720-dd15c02e7e7b)

4. As observed, node ABC retains the 'organization' icon. The system assigns the first icon encountered and ignores subsequent conflicting icons for the same node.

## Preferred Icon Not in List?

1. Go to [Font Awesome](https://fontawesome.com/)

2. Let's open the Discord icon widget.

![image](https://github.com/user-attachments/assets/986b7a62-5659-425b-9c1f-563db9ecb948)

3. Click on **f392** (highlighted in red) to automatically copy the text to the clipboard.

4. Paste it as Icon value and after edit as **\uf392**

![image](https://github.com/user-attachments/assets/3c706aef-35ec-4fa3-9ac7-28b1414ff5aa)

5. The following result will be generated.

![image](https://github.com/user-attachments/assets/2684d594-eec6-4c1d-bd36-1a6a719f995b)

