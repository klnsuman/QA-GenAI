Level1 Answer :
	Ø RAG gives relevant external information when answering a question.
	Ø Fine tuning changes the model by training it or by giving it extra information by changing its weights or params.
	Ø Application Relies on Data that’s changing constantly -> RAG is sensible starting point
	Ø However if u want the model to behave in a certain way , and perform a particular task ,then fine tuning is appropriate.

Level2 Answer :
	Ø Stronger Candidate explains : when RAG can go wrong and When Fine Tuning can go wrong.
	Ø RAG : Update the knowledge base , without retraining.
	Ø Fine Tuning can teach  specialized behavior but needs very good example.
		○ And when behavior changes u need a new training data and new training run that means cost of maintenance is heavy
	Ø RAG and Fine-Tuning are not mutually exclusive.
		○ Customer Assistant Can answer based on product documentation.
		○ While following company support procedures -  following fine tuning of model
Level3 Answer:
	Ø Fine-Tuning should never be the first option :
		○ It requires high quality training dataset.
		○ Poor training can make the good on training set ,but poor on unseen dataset.
		○ Relevant :
			§ When we have a specific failure pattern examples
			§ Enough useful examples
And have a Baseline to Beat
