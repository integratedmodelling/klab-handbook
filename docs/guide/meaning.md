# Find the meaning you need

An **observable** describes what you could observe. An **observation** is a particular result in a context. A **model** offers one way to produce it. Two models can both describe precipitation while covering different places, time intervals or measurement conventions.

A **worldview** supplies the shared concepts and their relationships. Before writing a model or requesting a quantity, check that the worldview means what you mean. A search result for “temperature” may refer to a different bearer from the one in your study.

## Inspect a concept

Open **Worldview** with an operational Reasoner. Enter a concept URN in the locator and press **Enter**, or browse the declaration tree. Select a concept to see its card and neighborhood. **Relations** lets you choose which relationships to display. Use **Previous concept** to return after following a related concept.

| If you need to know… | Inspect… |
| --- | --- |
| Whether a term is more specific than another | Its **Subclass** relations. |
| What a quality depends on | **Of: native bearer**. This can explain why a particular subject is required. |
| Whether a type can be contained in another | **Contains / within**. A declared relation alone gives no count of observed members. |
| Which identities the worldview requires | **Requires identity / realm** and the concept card. Find a binding for the identity if the declaration requires one. |

## Compose and reuse an expression

1. Open the composer with **Ctrl+Shift+Space** in a source editor, **Shift+Space** in the Worldview locator, or the concept icon in a twin panel.
2. Type at least two characters of a concept name. Inspect a proposal, then press **Enter** or double-click it to confirm. Continue through compatible operators and terms. Colored tokens are confirmed. The trailing search field is still editable.
3. Once the declaration is complete, clear any unconfirmed query. Use the copy icon for its exact spelling, or accept with the arrow or **Ctrl+Enter** in the input.

The destination controls what happens. The locator explores the concept, a source editor inserts the declaration, and a digital-twin panel submits a request after checking its context. For externally maintained identifiers, choose the **Authorities** source in the composer. [Choose an authority identity](../modeling/authorities.md)

The same observable language appears in worldview declarations and k.IM models. In a value position it can be written as a semantic literal, for example `{{ earth:Elevation }}` in a worldview that defines that term. k.Actors uses the literal form to pass meaning to a behavior. Including a unit in a model output helps the service interpret the numeric result. [Write a semantic model](../modeling/models.md)
