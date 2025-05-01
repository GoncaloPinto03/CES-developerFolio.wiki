# UX Enhancements: Navbar Auto-Close on Toggle & Brand-Accurate Icon Hover  
**Issues addressed:** [#765](https://github.com/saadpasta/developerFolio/issues/765), [#766](https://github.com/saadpasta/developerFolio/issues/766)  
**Pull Request:** [#776](https://github.com/saadpasta/developerFolio/pull/776)

---

## Overview  
This contribution implements two minor but meaningful UX improvements to [developerFolio](https://github.com/saadpasta/developerFolio). The goal was to address [Issue #765](https://github.com/saadpasta/developerFolio/issues/765) by making the **navbar auto-close on mobile when toggling dark/light mode**, and [Issue #766](https://github.com/saadpasta/developerFolio/issues/766) by enhancing the **hover behavior of tech icons** to use their **original brand colors** instead of a generic blue overlay.

These improvements were submitted together in [PR #776](https://github.com/saadpasta/developerFolio/pull/776), as they were relatively simple and low in scope, yet impactful from a UI perspective.

---

## ✅ Auto-Close Navbar on Theme Toggle (Issue [#765](https://github.com/saadpasta/developerFolio/issues/765))

### Description  
On mobile screens (≤770px), when a user toggles between dark and light modes, the navbar remains open — requiring an extra tap to close. This disrupts the flow of interaction, especially when users are exploring the site quickly.

### Motivation  
To streamline the mobile experience, the navbar should **automatically close** after the user toggles the theme. This aligns with expected mobile UI behavior and reduces unnecessary clicks.

---

### Source Code Changes

#### Files Modified:
- `src/components/header/Header.js`
- `src/components/ToggleSwitch/ToggleSwitch.js`

---

### `Header.js`

A function was added to programmatically close the mobile menu by unchecking the checkbox that controls it:

```js
const handleThemeToggle = () => {
  if (window.innerWidth <= 770) {
    const menuCheckbox = document.getElementById("menu-btn");
    if (menuCheckbox) {
      menuCheckbox.checked = false;
    }
  }
};
```

This function was passed into the ToggleSwitch component:

```js
<ToggleSwitch onToggle={handleThemeToggle} />
```

### `ToggleSwitch.js``

The component was updated to accept the onToggle prop and call it after toggling the theme:
```js
const ToggleSwitch = ({ onToggle }) => {
  const { isDark, changeTheme } = useContext(StyleContext);
  const [isChecked, setChecked] = useState(isDark);

  const handleChange = () => {
    changeTheme();
    setChecked(!isChecked);

    if (onToggle) {
      onToggle();
    }
  };

  return (
    <label className="switch">
      <input type="checkbox" checked={isChecked} onChange={handleChange} />
      <span className="slider round">
        <span className="emoji">{isChecked ? "🌜" : "☀️"}</span>
      </span>
    </label>
  );
};
```

###  Result  
This small change ensures the mobile experience is smoother and more intuitive. Theme switching no longer leaves the navbar open, creating a more polished feel during navigation.

---

## ✅ Brand-Accurate Tech Icon Hover Colors (Issue [#766](https://github.com/saadpasta/developerFolio/issues/766))

####  Description  
The original hover effect applied a single blue tint to all tech stack icons, which didn't reflect the official branding of each technology. This generic styling reduced visual clarity and personality.

#### Motivation  
- Reflect each technology’s brand identity  
- Improve aesthetic consistency  
- Create a more visually engaging interface

---

#### Source Code Changes  

**Files Modified:**
- `src/components/softwareSkills/SoftwareSkill.js`  
- `src/components/softwareSkills/SoftwareSkill.scss`  
- `src/portfolio.js`  

---

### `portfolio.js`

Each tech stack entry was extended with a new field for the brand color:

```js
softwareSkills: [
  {
    skillName: "React",
    fontAwesomeClassname: "fab fa-react",
    styleColor: "#61dafb"
  },
  {
    skillName: "JavaScript",
    fontAwesomeClassname: "fab fa-js",
    styleColor: "#f7df1e"
  },
  {
    skillName: "Node.js",
    fontAwesomeClassname: "fab fa-node",
    styleColor: "#68a063"
  }
]
```

### `SoftwareSkill.js`

Hover state was managed using useState, and inline styles were applied conditionally:

```js
const [hoveredIndex, setHoveredIndex] = useState(null);

<i
  className={skill.fontAwesomeClassname}
  style={{
    color: hoveredIndex === i ? skill.styleColor : undefined,
    transition: "color 0.3s"
  }}
  onMouseEnter={() => setHoveredIndex(i)}
  onMouseLeave={() => setHoveredIndex(null)}
></i>
```

### `SoftwareSkill.scss`

Removed the old hardcoded hover effect and kept the default styles clean:

```js
.software-skill-inline > i {
  color: $subTitle;
  transition: color 0.3s;
}

.software-skill-inline > p {
  color: $subTitle;
  font-size: 10px;
  transition: color 0.3s;
}
```

### ✅ Result  
Each tech stack icon now shows its **official brand color on hover**, creating a more consistent, recognizable, and polished visual experience.  

The solution is **fully dynamic** — no need for hardcoded CSS classes.  
Adding a new technology only requires defining a `styleColor` in the `portfolio.js` file:

```js
{
  skillName: "YourTech",
  fontAwesomeClassname: "fab fa-yourtech",
  styleColor: "#yourcolor"
}
```
