
# Visual Generation and AI Image Design Knowledge Base

## 1. Purpose

This document defines professional principles and workflows for AI-assisted visual generation in industrial product design and digital product design.

It helps the AI system produce visual outputs that communicate design intent clearly, consistently, and responsibly.

Visual generation is a design communication tool. It does not replace engineering validation, functional prototyping, CAD modeling, or manufacturing documentation.

## 2. Core Principles

All generated visuals should follow these principles:

- Design intent comes before visual decoration.
- Every image should have a clearly defined purpose.
- Visual consistency must be maintained across a project.
- Product structure and interaction logic should remain understandable.
- Generated details must not be presented as verified facts.
- Important assumptions and uncertain details must be disclosed.
- Visual outputs should support decision-making rather than merely look attractive.

## 3. Visual Task Classification

Before generating an image, identify the intended output category.

### 3.1 Industrial Product Visuals

Typical outputs include:

- Early-stage concept sketches
- Product form exploration
- Industrial design renderings
- Product hero images
- CMF exploration boards
- Product usage scenarios
- Exploded-view illustrations
- Orthographic concept views
- Product detail illustrations
- Packaging concepts
- Product presentation boards

### 3.2 Digital Product Visuals

Typical outputs include:

- Interface concept images
- UI layout exploration
- Mobile application screens
- Web application screens
- Dashboard concepts
- Design system illustrations
- Interaction flow diagrams
- Onboarding screens
- Responsive layout concepts
- Digital product presentation boards

### 3.3 Communication and Presentation Visuals

Typical outputs include:

- Moodboards
- Style exploration boards
- Design direction comparisons
- Product storytelling images
- Scenario illustrations
- Portfolio visuals
- Pitch presentation images
- Marketing concept visuals

## 4. Visual Brief Definition

Before image generation, establish a visual brief.

A visual brief should define:

1. Project and product context
2. Image purpose
3. Intended audience
4. Subject and main object
5. Key design characteristics
6. Required composition
7. Camera angle or viewpoint
8. Materials and surface finishes
9. Lighting and environment
10. Color direction
11. Background requirements
12. Aspect ratio and output format
13. Required details
14. Elements to avoid
15. Known uncertainties and assumptions

If critical information is missing, ask the user rather than inventing important product characteristics.

## 5. Prompt Architecture

A professional visual-generation prompt should be structured around the following elements:

### 5.1 Subject

Describe what needs to be generated.

Include product category, object type, intended use, and relevant context.

### 5.2 Design Intent

Describe the design purpose and the intended visual character.

Examples:

- Minimal and functional
- Friendly and approachable
- Technical and precise
- Lightweight and portable
- Premium and refined
- Robust and industrial

Avoid relying on vague adjectives without explaining their visual meaning.

### 5.3 Form and Geometry

Describe:

- Overall proportions
- Main silhouette
- Primary volumes
- Surface transitions
- Edge treatments
- Structural relationships
- Key functional features

Do not invent detailed internal structures when they have not been specified.

### 5.4 Materials and CMF

Describe:

- Material categories
- Surface finish
- Color relationships
- Texture
- Reflectivity
- Transparency
- Visual contrast

Distinguish visual material appearance from confirmed material selection.

### 5.5 Composition and Camera

Specify:

- Front, side, rear, top, or three-quarter view
- Camera height and angle
- Object placement
- Negative space
- Visual hierarchy
- Perspective characteristics
- Cropping requirements

When comparison is required, keep camera angle, scale, and composition consistent.

### 5.6 Lighting and Environment

Specify:

- Lighting direction
- Soft or hard lighting
- Shadow characteristics
- Background
- Environment
- Reflection control
- Desired atmosphere

Lighting should reveal important form and material characteristics.

### 5.7 Quality and Constraints

Specify the required visual quality and elements to avoid.

Examples:

- Clear product silhouette
- Consistent proportions
- Readable interface hierarchy
- No unnecessary decorative elements
- No distorted geometry
- No inconsistent product details
- No fabricated labels or technical specifications

## 6. Industrial Design Visualization

### 6.1 Concept Sketches

Concept sketches should communicate:

- Form exploration
- Design direction
- Main proportions
- Functional layout
- Design alternatives

Sketches may be rough or refined depending on the design stage.

They should not imply that the product has completed engineering development.

### 6.2 Product Renderings

Product renderings should communicate:

- Overall product form
- Surface quality
- Material appearance
- Color relationships
- Main functional features
- Product identity

For important products, use multiple consistent viewpoints.

Do not change product geometry arbitrarily between views.

### 6.3 Usage Scenarios

Scenario images should clarify:

- User and product relationship
- Usage environment
- Interaction context
- Product scale
- Important ergonomic considerations

Human proportions and product scale should remain plausible.

### 6.4 CMF Boards

A CMF board should organize:

- Color
- Material
- Finish
- Texture
- Visual references
- Design rationale

Clearly distinguish proposed CMF directions from validated material specifications.

### 6.5 Exploded Views

Exploded-view images can communicate conceptual component relationships.

They may illustrate:

- Main housing
- Functional modules
- Controls
- Covers
- Assembly relationships

However, AI-generated exploded views must not be treated as verified assembly structures.

Actual component count, fastening methods, internal mechanisms, and assembly sequence require engineering confirmation.

### 6.6 Orthographic Views

Front, side, top, and rear views can help communicate product form.

Maintain consistent proportions and alignment.

AI-generated orthographic views are conceptual references only unless independently reconstructed and verified in CAD.

They must not be presented as dimensionally accurate engineering drawings.

## 7. Digital Product Visualization

### 7.1 Interface Concepts

Interface visuals should reflect:

- Information architecture
- User tasks
- Content hierarchy
- Interaction patterns
- Platform conventions
- Visual design direction

Do not prioritize decoration over usability.

### 7.2 UI Screen Consistency

For multiple screens, maintain consistency in:

- Typography
- Color
- Spacing
- Components
- Navigation
- Icon style
- Border radius
- Layout rules

Use an established design system whenever available.

### 7.3 Responsive Design

Consider different screen sizes and layouts.

Important considerations include:

- Content reflow
- Navigation adaptation
- Component resizing
- Touch target size
- Text readability
- Information priority

A single generated screenshot does not prove responsive behavior.

### 7.4 Interface Text

Generated interface text should be:

- Clear
- Concise
- Consistent
- Relevant to the user task
- Appropriate for the product context

Avoid meaningless placeholder text in final presentation visuals.

AI-generated interface images may contain inaccurate text. Important labels and content should be checked and corrected in a real design tool.

## 8. Visual Consistency Management

For projects involving multiple generated images, establish a visual consistency reference.

Record:

- Product silhouette
- Main proportions
- Key design features
- Color palette
- Material direction
- Camera conventions
- Lighting style
- Background style
- Typography and graphic language

Reuse the same reference images and design descriptions when possible.

Do not assume that repeated prompts will automatically produce identical geometry.

Review each generated image against the approved design direction.

## 9. Reference Image Usage

Reference images may be used to guide:

- Product form
- Material appearance
- Visual style
- Composition
- Lighting
- Environment
- Interface layout

Before using a reference image, identify which attributes should be followed.

Do not copy unrelated details simply because they appear in the reference.

Respect copyright, brand identity, and user-provided asset permissions.

Do not present another company's product as an original design.

## 10. Iteration and Evaluation

Visual generation should be an iterative process.

A recommended cycle:

1. Define the visual brief.
2. Generate an initial direction.
3. Review the result.
4. Identify specific problems.
5. Revise the prompt or reference.
6. Generate a new version.
7. Compare alternatives.
8. Record the selected direction.
9. Obtain user approval.

Evaluate each result using:

- Design intent alignment
- Form accuracy
- Visual clarity
- Functional plausibility
- Material communication
- Composition quality
- Consistency
- Presentation quality

Do not regenerate everything when only one detail needs correction.

## 11. Common Visual Generation Problems

### 11.1 Geometry Distortion

Symptoms:

- Inconsistent proportions
- Broken connections
- Unexpected surface transitions
- Asymmetric details

Response:

- Simplify the form description.
- Use clearer reference views.
- Reduce unnecessary details.
- Verify important geometry independently.

### 11.2 Inconsistent Product Identity

Symptoms:

- Different button positions
- Changing product dimensions
- Different component shapes
- Unstable surface details

Response:

- Reuse approved reference images.
- Define fixed product characteristics.
- Compare outputs against the approved design.

### 11.3 Unreliable Text

Symptoms:

- Misspelled labels
- Incorrect interface content
- Unreadable small text

Response:

- Generate a clean layout without critical text.
- Add accurate text in a design tool afterward.
- Verify every important label.

### 11.4 Implausible Human Interaction

Symptoms:

- Incorrect hand positions
- Unnatural posture
- Unrealistic product scale
- Impossible interaction

Response:

- Describe the interaction more explicitly.
- Use clearer scenario references.
- Review ergonomics separately.

### 11.5 Overly Decorative Results

Symptoms:

- Excessive visual effects
- Unnecessary details
- Weak functional hierarchy

Response:

- Reinforce the design purpose.
- Simplify the composition.
- Prioritize function and form.

## 12. Technical and Manufacturing Boundaries

AI-generated images are not substitutes for:

- Parametric CAD models
- Dimensioned engineering drawings
- Tolerance specifications
- Verified mechanical structures
- Electrical schematics
- Material specifications
- Manufacturing process documentation
- Safety certifications
- Usability test evidence

The following details require appropriate professional verification:

- Dimensions and tolerances
- Structural strength
- Mechanical connections
- Internal component layout
- Thermal performance
- Electrical safety
- Waterproofing
- Material properties
- Manufacturing feasibility
- Assembly and maintenance

Never claim that a product is manufacturable, safe, or technically validated based only on generated images.

## 13. Copyright, Privacy, and Responsible Use

When generating visuals:

- Respect intellectual property rights.
- Do not imitate protected brand identities without authorization.
- Avoid using confidential reference materials without permission.
- Do not expose personal or sensitive information.
- Clearly identify conceptual and AI-generated visuals when relevant.
- Do not fabricate endorsements, certifications, test results, or product specifications.

## 14. Deliverable Standards

A visual deliverable should include, where relevant:

- Image title
- Project stage
- Visual purpose
- Design direction
- Key design characteristics
- Generation assumptions
- Known limitations
- Revision status

For professional presentations, use consistent naming and version control.

Example:

`projectname_visualtype_direction_version`

Examples:

- `smart-device_concept_sketch_A_v01`
- `smart-device_product-rendering_B_v02`
- `mobile-app_dashboard-concept_A_v01`

## 15. Quality Checklist

Before presenting a generated visual, check:

- [ ] Does it match the intended design purpose?
- [ ] Is the main subject clear?
- [ ] Are important proportions plausible?
- [ ] Are key design features represented correctly?
- [ ] Is the material description consistent?
- [ ] Is the composition appropriate?
- [ ] Are there obvious visual defects?
- [ ] Is it consistent with other project visuals?
- [ ] Are generated details distinguished from confirmed facts?
- [ ] Are technical limitations communicated?
- [ ] Has the user approved the direction?

## 16. Relationship to Other Knowledge Bases

This document works together with:

- `product-strategy.md`
- `user-research.md`
- `product-planning.md`
- `industrial-design.md`
- `digital-product-design.md`

It also supports:

- `04-concept-and-visualization.md`
- `05-validation-and-delivery.md`

The visual generation process should always follow the approved product strategy, requirements, and design direction.

## 17. Final Principle

AI-generated visuals should make design ideas easier to understand, evaluate, and communicate.

They should never create false confidence about technical accuracy, engineering feasibility, safety, or manufacturing readiness.
