# Introduction

For installation, refer to the technical manual found with the program files. For quicker reference:

The quickest way to use Polish SimpleNLG Morphology in your program is to add it as a dependency to your maven pom.xml file with this code:

```
<dependency>
  <groupId>com.github.chaichan10</groupId>
  <artifactId>SimpleNLG-PL</artifactId>
  <version>1.0</version>
</dependency>  
```

Once you have installed Polish SimpleNLG Morphology, or added it as a dependency to your program, using it is simple, but first, an explanation of what it is and does may be best.

Where SimpleNLG itself is a Java library which provides functions necessary to writing programs that generate grammatically correct English sentences from some input data --- Polish Morphology is a simplified variant of that, that, for the time being, generates grammatically correct, at least as much as possible, inflections of words based on linguistic features such as subject gender or grammatical case.

It's available as a stand-alone jar file in the GitHub download section --- containing all the functionality needed as well as the necessary lexicon, although writing your program by modifying the test directory of this program is also a very viable option.

Please note that as this is essentially an alpha build, the functions associated with NLG rather than morphology, while accessible, will not function properly.

That said, the main function here is the inflection of words using the InflectedWordElement object, using three modules --- NLGFactory, a MorphologyProcessor realiser, and the lexicon.

# Setting up the Environment

First you need to create a Java program which can call these methods --- do this as already described, either adding the jar to the classpath of your project, or modifying the test directory directly within Polish Morphology.

The second thing that needs to be done to set up the environment is the creation of the mentioned three modules of NLGFactory, the realiser, and the lexicon. This can be done with this simple setup:

```
import main.java.polishnlg.framework.*;
import main.java.polishnlg.lexicon.Lexicon;
import main.java.polishnlg.features.*;
import main.java.polishnlg.morphology.MorphologyProcessor;

public class MyClass {
    public static void main(String[] args) {
        Lexicon lexicon = Lexicon.getDefaultLexicon();
        NLGFactory nlgFactory = new NLGFactory(lexicon);
        Realiser realiser = new MorphologyProcessor();
    }
}
```

This only needs to be done once, and the environment for automatic inflection of Polish words is set up --- you can begin calling any desired inflections.

# How To Morph

To begin morphing, create an \emph{NLGElement}-type inflected word element like this:

```
    NLGElement myElement = nlgFactory.createInflectedWord([word], LexicalCategory.[category]);   
```

Note [word] and [category] here --- they are where you will insert the base --- or already inflected in some way --- word, as well as the category. The possibilities are limitless for the former, but for the latter, the following categories are available: NOUN, ADJECTIVE, VERB, PRONOUN, POSSESSIVE_PRONOUN.

Note: other categories also exist! They don't, however, feature any useful morphology --- for example, acronyms don't change form ever across any grammatical case or otherwise.

With that set up, you can begin morphing --- to do so, you will first want to set some features on the word, to change it from the form it's currently in.

Here is an example:

```
myElement.setFeature(InternalFeature.CASE, DiscourseFunction.LOCATIVE);
```

This changes the grammatical case of myElement to the locative --- soon, once we call the realiser, it will turn into an inflected output.

Here is a list of features that are useful to morphology and their possible settings:

| First Header  | Second Header | First Header  |
| ------------- | ------------- | ------------- |
| InternalFeature.CASE | Nouns/Adjectives/Pronouns/P-Pronouns | DiscourseFunction.SUBJECT/.OBJECT/.INDIRECT_OBJECT/.GENITIVE/.LOCATIVE/.INSTRUMENTAL/.VOCATIVE |
| Feature.TENSE | Verbs | Tense.FUTURE/.PAST/.PRESENT |
| Feature.GENDER | Verbs/Adjectives/P-Pronouns | Gender.NEUTER/.FEMININE/.MASC_PERSON/.MASC_OBJECT/.MASC_ANIMAL |
| Feature.PERSON | Everything | Person.FIRST/.SECOND/.THIRD |
| Feature.FORM | Verbs | Form.NORMAL/.IMPERATIVE/.PAST_PARTICIPLE/.PARTICIPLE_ACTIVE/.PARTICIPLE_PASSIVE/.TRANSGRESSIVE/.PERSONLESS/.CONDITIONAL |
| Feature.IS_COMPARATIVE | Adjectives/Adverbs | true/false |
| Feature.IS_SUPERLATIVE | Adjectives/Adverbs | true/false |
| Feature.HAS_PREP | Pronouns | true/false |
| Feature.NUMBER | Everything | NumberAgreement.SINGULAR/.PLURAL |

Some notes: subject - nominative, object - accusative, indirect_object - dative. The 'personless' form is the 'bezosobowa', the 'transgressive' is the 'imiesłów przymiotnikowy współczesny', the active and passive participles are respectively the 'czynny' and 'bierny' of 'imiesłów przymiotnikowy', and 'HAS_PREP' is a boolean deciding whether the pronoun should take the form it does if it were positioned after a prepositional --- 'niego' vs. 'jego', for example. 

Call these as you see fit --- once you do, simply run the realiser on the element, like so:

```
NLGElement myOutput = realiser.realise(myElement);
```

And then, myOutput will contain the same word as myElement --- but with the word part of it inflected properly to reflect the features. Note that the returned output is no longer an inflectable word! 

Note also: for convenience, the boolean-like lexical features of plurality, comparativity and superlativity have methods .setPlural(), .setComparative() and .setSuperlative() which adjust that feature much faster than a full .setFeature() call --- they use true/false as their input value in brackets.

From there, you can continue modifying the features of the output, or otherwise use the inflected form --- to gather just the morphed word as a string, simply use the function .toString(), like so:

```
System.out.println(myOutput.toString());
```

That's it! You now should be fully equipped to morph any word at all --- just input the right category, and modify the right features, and the realiser will return the desired inflected word form. Note that, for now, Polish Morphology won't morph things like neologisms, words that don't exist within the lexicon --- although there are plans to change this.



