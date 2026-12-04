We need the base chrome components that frame every editor screen - the top navbar and the left sidebar shell. These will be reused and extended in every chapter that follows 

## Editor navbar 
Create `components/editor/editor-navbar.tsx

Requirements
- fixed-height, top navbar
- left, center and right sections
- left section contains a sidebar toggle button
- use `panelLeftOpen` / `panelLeftClose` icons based on sidebar state
- right section stays empty for now
- dark background with subtle bottom border.


### Create project sidebar component

Requirements
- sidebar should float above editor canvas
- opening it should not push page content
- slides in from the left
- accepts `isOpen` props
- header with `Projects` title + close button
- Shadcn `Tabs`
    - My Projects
    - Shared
- both tabs show empty placeholder state
- Full-width `New Project` button at the bottom with plus icon


### Dialog Pattern

Use the existing color tokens from `globals.css` for dialog styling

Support
- title
- description
- footer actions

Do not build actual dialogs yet

### Check when done
- new components compile without typescript errors
- no lint erros
- dialgo pattern is ready for future use. 


