<p align="center">
<img src="https://www.daggala.com/static/228867c3668e439101821568a8a03b54/19ca5/sc.png" alt="React" />
<h1 align="center"> Styled Components </h1>
</p>

## Wat is Styled Components?
"Styled Components refereert hier niet naar de verzamelterm van gestijlde componenten, maar eerder naar een library die ons toelaat CSS in JavaScript te schrijven. Styled Components is dus een soort bibliotheek waarmee we CSS code kunnen integreren in JavaScript, om op die manier componenten te stijlen.

Het ontstaan van Styled Components is daarom ook direct te heleiden naar de nood aan een goede en duidelijke manier om CSS te definiëren naast bestaande Reactcomponenten. Het doel was niet alleen het gebruiksgemak voor de gebruiker te maximaliseren, maar ook de developer experience."
*Bron: https://mediasoft.be/blog/styled-components-voor-performante-websites-en-applicaties*

## Hoe heb ik Styled Components gebruikt?
De complexiteit die je kunt bereiken met Styled Components is het best zichtbaar in m'n `Button` component:
```js
import styled, { css } from 'styled-components'
import type { ButtonVariants } from "./index";

export const StyledButton = styled.button<{
    variant: ButtonVariants,
    image: string,
    selected: boolean,
    [key: string]: any
}>(({ variant, image, selected }) => css`

  font-weight: 600;
  
  ${variant === 'thumbnail' &&
    css`
      box-sizing: border-box;
      display: block;
      width: fit-content;
      padding: 14px 36px 12px 36px;
      text-align: center;
      background: #ffffff;
      border: 0 solid rgba(72, 149, 239, .25);
      border-radius: 6px;
      box-shadow: 0 3px 15px rgba(72, 149, 239, 0.2);
      
      ${image && css`
        width: 130px;
        aspect-ratio: 1/1;
        padding: 21px 32px;
      `}
      
      transition: all 150ms ease-in-out;

      &:active {
        border: 1px solid rgba(72, 149, 239, .3);
        box-shadow: 0 1.5px 7.5px rgba(72, 149, 239, 0.2);
      }

      &:hover {
        cursor: pointer;
        box-shadow: 0 1.5px 7.5px rgba(72, 149, 239, 0.2);
      }

      ${selected && css`
        border: 1px solid rgba(72, 149, 239, .3);
        box-shadow: 0 1.5px 7.5px rgba(72, 149, 239, 0.2);
      `}
      
      label {
        width: 100%;
        display: inline-block;
        overflow: hidden;
        white-space: nowrap;
        text-overflow: ellipsis;
        cursor: pointer;
      }

      img {
        display: block;
        height: 60px;
        margin: 0 auto 12px;
      }
    `
    
  }
`)

```