# SNiFi Wiki

The SNiFi project responds to a clear market need by providing easy-to-use software for monitoring and securing home networks and small and medium-sized networks. Nowadays, where most network solutions are aimed at companies and require advanced technical knowledge, SNiFi stands out for its ease of use. Its main goal is to ensure network security by monitoring network traffic, detecting unusual activities and notifying them at the right time. The target group of the project are users of home or small and medium-sized networks for whom broadly understood security issues play an important role. The product is aimed primarily at people who do not have specialized IT knowledge. The project brings added value by reducing network downtime, improving its efficiency and providing support that was previously only available to large enterprises.


![main panel](https://github.com/DamianJudek/SNiFi/assets/69302238/b5dd9db6-b8f9-40f0-ba2b-10b913c0aa94)

## User documentation
## Maintenance documentation
### Frontend

#### Libraries

List of libraries and technologies used in SNiFi with their versions:

* React 18.2.0
* Material UI 5.15.16
* React Router DOM 6.23.3
* React Drag and Drop Files 2.3.10
* Styled Components 6.1.9
* Typescript 5.2.2
* Eslint 8.57.0
* Prettier 3.2.5

#### Folder structure 

To create the frontend, we used **React** in combination with **Vite** which is a build tool that aims to provide a faster and leaner development experience for modern web projects. The project structure was based on the Vite + React + TS template and looks as follows. 

```
├── .vite
├── dist
├── node_modules
├── public
├── src
│   ├── assets
│   │   ├── fonts
│   │   ├── icons
│   ├── components
│   │   ├── *.tsx
│   │   ├── *.styled.ts
│   │   ├── *.interface.ts
│   ├── hooks
│   │   ├── *.tsx
│   ├── routes
│   │   ├── *.tsx
│   │   ├── **/*.styled.ts
│   ├── styles
│   │   ├── theme
│   │   ├── *.ts
│   ├── utils
│   │   ├── *.ts
│   ├── api.ts
│   ├── App.tsx
│   ├── main.tsx
├── .dockerignore
├── index.html
├── package-lock.json
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

#### Workflow of creating a component

Each component is located in a separate folder under the path _component/_. By default, there are 4 types of files in the folder.

 * The first one with the `.tsx` extension is the main component code. The entire part of logic in which we define the behavior of the component and what it is responsible for.
 * The second one with the extension `.styled.ts` is a file that is responsible for defining the visual side of the component. Styled Components, one of the CSS in JS libraries, was used for this purpose.
 * The third type of extension is `.interface.ts` in which we define the data model on which the component works. Here we define, for example, 'props' that the component accepts
 * The fourth additional one is `.functions.ts`, which contains auxiliary functions that only make sense to exist in the context of a given component. In other words, if there is no point in separating them into folder utils

<img width="244" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/f0f0abc1-bc9a-4682-866e-49dd2c6f7922">

#### Theming

In order to ensure the consistency of the application's appearance, a globally available theme object was created, available for visual components in `.styled.ts `files. The theme object includes:
* fonts
  - Inter
  - Roboto
  - Icomoon
* font weights
* color palette
* spacings

**Example:**
```
export const Info = styled.div`
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-left: ${({ theme }) => theme.spacing.small};
`;
```

#### Icons

To conveniently manage icons, we used the **Icomoon** platform. It allows you to save icons as a font. Thanks to this, we are able to manipulate the color, size and spacing of icons from the code level. All this without having to modify the icon each time in dedicated tools such as **Inkscape**. The icon file is located in the folder _fonts/icons/icomoon.ttf_. To use the icon, simply import a file such as a regular font in the `index.html` file. To add new icons to the collection, go to _https://icomoon.io/_, upload the previous `icomoon.ttf` file and the new icons. The application will generate a new font file for us.

To use the icon in the code, we created the `Icon` component. It takes a parameter called `name` to which we must pass the name of the icon we want to display

**Usage example:**

```
    <Icon name="settings" />
```

#### Typography

In order to maintain the consistency of text styling in the application, an auxiliary file was created in styled components called `typography.ts`. It defines the appearance of all texts in the application. In order to use ready-made functions providing styles, import the `typography.ts` file in the component and select a particular function from it.

**Example:**

```
import { H3 } from "../../styles/typography";

export const Title = styled.h2`
  ${H3};
  text-align: left;
  margin: 0 0 ${({ theme }) => theme.spacing.small} 0;
`;
```

#### API integration

In order to keep the code clean, the logic of retrieving data from the API has been separated from the component logic. All functions for interacting with the API are located in the `api.ts` file

**Example:**

```
export const getPredictStatus = async (scanId: string) =>
  fetch(`${mlBase}/predict/${scanId}`, {
    method: "GET",
  });
```

#### Views

To create views in the application, we used **React Router DOM**. This is a library that allows you to manage routing in React applications. Routing is the process of deciding which part of your application should be rendered based on the current URL. React Router DOM provides the tools and components to accomplish this task, allowing you to create complex applications with multiple views and paths.

The frontend application consists of 4 basic views. All views were imported in the `RouterContainer.tsx` file. In case of further development of the application, this is an ideal place to add additional views.

**Adding new route:**

```
const RouterContainer = () => {
  return (
    <>
      <BrowserRouter>
        <Header />
        <Layout>
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="design" element={<Design />} />
            <Route path="settings" element={<Settings />} />
            <Route path="notifications" element={<Notifications />} />
            {/* You can add new route here */}
          </Routes>
        </Layout>
      </BrowserRouter>
    </>
  );
};
```

For application development purposes, the `/design` path has been added. Most of the components are provided for presentation and familiarization with the values ​​they assume.

![image](https://github.com/DamianJudek/SNiFi/assets/69302238/02c9aed3-0735-4e37-95f4-98e82be07e95)



### Backend
### AI model
## Architecture