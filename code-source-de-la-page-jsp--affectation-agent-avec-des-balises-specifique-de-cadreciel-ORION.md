<%@ taglib uri="http://java.sun.com/jsf/core" prefix="core"%>
<%@ taglib uri="http://java.sun.com/jsf/html" prefix="html"%>
<%@ taglib uri="http://agriculture.gouv.fr/orion/jsf/html"
	prefix="orion"%>
<%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles"%>
<%@ taglib uri="http://agriculture.gouv.fr/orion/jsf/html/async"
	prefix="orion-async"%>

<!-- TODO cbu ecran a tester -->
<orion:form controllerRef="affectationAgentHorsPriveFC"
	type="fr.gouv.agriculture.dag.agorha.business.view.ga.au.AffectationAgentHorsPriveView"
	container="${container}">

	<orion:panel
		rendered="#{affectationAgentHorsPriveFC.formModel.object.sansChangementRendered}">

		<html:panelGrid columns="1">

			<%-- Aff. Administrative --%>
			<html:panelGrid columns="3">
				<orion:outputText name="numeroStructureAdmin"
					label="Aff. Administrative :" id="numeroStructureAdmSansChangement" />
				<orion:outputText name="structureAdministrative.libelle"
					id="libelleStructureAdmSansChangement" labelPosition="IGNORED"
					label="" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Hors Europe--%>
			<orion:checkBox label="Hors d'Europe :" name="indHorsEurope"
				id="idHorsEuropeSans" />
			<%-- RES_ORG Fin--%>
			<%-- Emploi gagé --%>
			<html:panelGrid id="emploiGageRenderedSansChangement">
				<orion:checkBox name="indEmploiGage"
					rendered="#{affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}"
					disabled="#{affectationAgentHorsPriveFC.formModel.object.codeProcedureIND || affectationAgentHorsPriveFC.formModel.object.codeProcedureRID || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && (affectationAgentHorsPriveFC.formModel.object.codeVarianteB || affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}"
					label="Emploi gagé :" id="emploiGageSansChangement" />
				<orion-async:asyncOnKeyPress
					refresh="agentVacataireSurCreditRemunereSansChangement,
							libelleImputationBudgetaireSansChangement"/>
				<html:outputText
					rendered="#{!affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}" />
			</html:panelGrid>

			<%-- Imputation budgetaire --%>
			<html:panelGrid columns="4"
				id="agentVacataireSurCreditRemunereSansChangement"
				rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}">
				<orion:outputText name="programmeImputationBudgetaire"
					label="Imputation budgetaire :"
					id="programmeImputationBudgetaireSansChangement" />
				<orion:outputText name="actionImputationBudgetaire"
					labelPosition="IGNORED" label=""
					id="actionImputationBudgetaireSansChangement" />
				<orion:outputText name="compteImputationBudgetaire"
					labelPosition="IGNORED" label=""
					id="compteImputationBudgetaireSansChangement" />

				<orion:outputText label="" name="libelleImputationBudgetaire"
					id="libelleImputationBudgetaireSansChangement"
					labelPosition="IGNORED"
					rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}" />
			</html:panelGrid>
			<%-- Aff. Opérationnelle --%>
			<html:panelGrid columns="2">
				<orion:outputText name="numeroStructureOperationelle"
					id="numeroStructureOperSansChangement"
					label="Aff. Opérationnelle :" />
				<orion:outputText name="structureOperationnelle.libelle"
					labelPosition="IGNORED" label=""
					id="libelleStructureOperSansChangement" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Nature Affectation et Gestion du poste --%>
			<orion:comboBox controller="natureAffectationHorsSansChangLC"
				id="IdNatureAffectatopSans" cacheable="true" required="true"
				label="Nature de l'affectation :"
				daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.NatureAffectationOperationnelleDAOImpl"
				type="fr.gouv.agriculture.dag.agorha.business.referentiel.NatureAffectationOperationnelle"
				displayProperty="libelle" name="natureAffectation" nullable="true" />
			<%-- RES_ORG Fin--%>

			<%-- Résidence admin. --%>
			<html:panelGrid columns="3">
				<orion:outputText name="codeResidenceAdministrative"
					label="Résidence admin. :" id="codeResidenceAdminSansChangement" />
				<orion:outputText name="residenceAdministrative.libelle"
					labelPosition="IGNORED" label=""
					id="libelleResidenceAdminSansChangement" />
			</html:panelGrid>
		</html:panelGrid>
	</orion:panel>


	<html:panelGrid
		rendered="#{affectationAgentHorsPriveFC.formModel.object.changementNonLieRendered}">

		<html:panelGrid columns="1">

			<%-- Aff. Administrative --%>
			<html:panelGrid columns="2">
				<orion:inputText size="6" required="true"
					name="numeroStructureAdmin" label="Aff. Administrative :"
					id="numeroStructureAdmNonlie">
					<orion-async:asyncOnKeyPress refresh="libelleStructureAdmNonLie"/>
					<orion:showPopUpButton url="/faces/commun/aides/structure.jsp"
						width="700" text="" tooltip="Recherche Aff. Administrative"
						height="590" />
				</orion:inputText>
				<orion:outputText name="structureAdministrative.libelle"
					labelPosition="IGNORED" label="" id="libelleStructureAdmNonLie"
					style="width:280px;" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Hors Europe --%>
			<orion:checkBox label="Hors d'Europe :" name="indHorsEurope"
				id="idHorsEuropeNonLie" />
			<%-- RES_ORG Fin--%>

			<%-- Emploi gagé --%>
			<html:panelGrid id="emploiGageRenderedNonLie">
				<orion:checkBox name="indEmploiGage"
					rendered="#{affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}"
					disabled="#{affectationAgentHorsPriveFC.formModel.object.codeProcedureIND || affectationAgentHorsPriveFC.formModel.object.codeProcedureRID || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && (affectationAgentHorsPriveFC.formModel.object.codeVarianteB || affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}"
					label="Emploi gagé :" id="emploiGageNonLie" />
				<orion-async:asyncOnKeyPress
					refresh="agentVacataireSurCreditRemunereNonLie,libelleImputationBudgetaireNonLie"/>
				<html:outputText
					rendered="#{!affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}" />
			</html:panelGrid>

			<%-- Imputation budgetaire --%>
			<html:panelGrid columns="4"
				id="agentVacataireSurCreditRemunereNonLie"
				rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}">
				<orion:outputText name="programmeImputationBudgetaire"
					label="Imputation budgetaire :"
					id="programmeImputationBudgetaireNonLie" />
				<orion:outputText name="actionImputationBudgetaire"
					labelPosition="IGNORED" label=""
					id="actionImputationBudgetaireNonLie" />
				<orion:outputText name="compteImputationBudgetaire"
					labelPosition="IGNORED" label=""
					id="compteImputationBudgetaireNonLie" />


				<orion:outputText name="libelleImputationBudgetaire"
					rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}"
					labelPosition="IGNORED" label=""
					id="libelleImputationBudgetaireNonLie" />
			</html:panelGrid>
			<%-- Aff. Opérationnelle --%>
			<html:panelGrid columns="2">
				<orion:inputText label="Aff. Opérationnelle :" size="6"
					name="numeroStructureOperationelle" id="numeroStructureOperNonLie"
					required="true">
					<orion-async:asyncOnKeyPress
						refresh="libelleStructureOperNonLie,emploiGageRenderedNonLie,
						codeResidenceAdminNonLie,libelleResidenceAdminNonLie,
						agentVacataireSurCreditRemunereNonLie"/>
					<orion:showPopUpButton url="/faces/commun/aides/structure.jsp"
						width="700" text="" tooltip="Recherche Aff. Opérationnelle"
						height="590" />
				</orion:inputText>
				<orion:outputText name="structureOperationnelle.libelle"
					labelPosition="IGNORED" label="" id="libelleStructureOperNonLie"
					style="width:280px;" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Nature Affectation et Gestion du poste --%>
			<orion:comboBox controller="natureAffectationHorsAvecChangLC"
				id="IdNatureAffectatopNonLie" cacheable="true" required="true"
				label="Nature de l'affectation :"
				daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.NatureAffectationOperationnelleDAOImpl"
				type="fr.gouv.agriculture.dag.agorha.business.referentiel.NatureAffectationOperationnelle"
				displayProperty="libelle" name="natureAffectation" nullable="true" />

			<%-- RES_ORG Fin--%>

			<%-- Résidence admin. --%>
			<html:panelGrid columns="2">
				<orion:inputText label="Résidence admin. :" size="6"
					name="codeResidenceAdministrative" required="true"
					id="codeResidenceAdminNonLie">
					<orion-async:asyncOnKeyPress refresh="libelleResidenceAdminNonLie"/>
					<orion:showPopUpButton
						url="/faces/commun/aides/residenceAdministrative.jsp" width="700"
						text="" tooltip="Recherche Résidence admin." height="700"
						id="residAdminNonLieGuide" />
				</orion:inputText>
				<orion:outputText name="residenceAdministrative.libelle"
					labelPosition="IGNORED" label="" id="libelleResidenceAdminNonLie"
					style="width:280px;" />
			</html:panelGrid>
			<%-- Remboursement frais chgt résidence --%>
			<orion:checkBox name="remboursementFrais" labelStyle="width:230px"
				label="Remboursement frais chgt résidence :" id="fraisNonLie" />
			<html:outputText />

			<%-- Motif de mobilité --%>
			<orion:comboBox controller="motifMobiliteHorsSansChangLC"
				id="motifMobiliteNonLie" cacheable="true" nullable="true"
				daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.MotifMobiliteDAOImpl"
				type="fr.gouv.agriculture.dag.agorha.business.referentiel.MotifMobilite"
				name="motifMobilite" displayProperty="codeLibelle"
				label="Motif de mobilité :" required="true"
				styleClass="short210ComboBox" />
		</html:panelGrid>
	</html:panelGrid>


	<html:panelGrid
		rendered="#{affectationAgentHorsPriveFC.formModel.object.changementLieRendered}">
		<html:panelGrid columns="1" id="IdAll">

			<html:panelGrid columns="2">
				<%-- Numéro de poste --%>
				<orion:inputText label="Numéro de poste : "
					labelStyle="width:150px;" size="6"
					styleClass="inputProperty agorha-numeric" name="numeroPoste"
					required="true" id="numeroPosteLie" valueStyle="width:50px;"
					style="width:280px;">
					<orion-async:asyncOnKeyPress refresh="IdSecteurBudgModif,numeroStructureOperLie,numeroStructureAdmLie,codeResidenceAdminLie"/>
					<orion:showPopUpButton url="/faces/commun/aides/poste.jsp"
						width="700" text="" tooltip="Recherche poste" height="590" />
				</orion:inputText>

				<%-- Secteur Budgetaire modifiable ou non --%>
				<orion:comboBox controllerRef="secteurBudgetaireLC"
					id="IdSecteurBudgModif" cacheable="true" label="Secteur budg. :"
					required="true"
					type="fr.gouv.agriculture.dag.agorha.business.referentiel.Secteur"
					name="secteurBudget" displayProperty="codeLibelleIntegral"
					labelStyle="width:110px;" valueStyle="width:225px;"
					disabled="#{!affectationAgentHorsPriveFC.formModel.object.sectBudgModifiable}" nullable="true">
				</orion:comboBox>
			</html:panelGrid>
			<%-- Aff. Administrative --%>
			<html:panelGrid columns="2">
				<orion:outputText name="numeroStructureAdmin"
					label="Aff. Administrative :" id="numeroStructureAdmLie" />
				<orion:outputText name="structureAdministrative.libelle"
					labelPosition="IGNORED" label="" id="libelleStructureAdmLie"
					style="width:280px;" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Hors Europe --%>
			<orion:checkBox label="Hors d'Europe :" name="indHorsEurope"
				id="idHorsEuropeLie" />
			<%-- RES_ORG Fin--%>

			<%-- Si la structure opérationnelle du poste est un établissement d'enseignement 
				     ==> la champ "Emploi gagé" est affiché et modifiable. 
				     Le champ "Emploi gagé" est non saisissable pour une demande d'initialisation ou de réinitialisation 
				     de  dossier(codeProcedure = "IND" ou "RID")--%>
			<html:panelGrid id="emploiGageRenderedLie">
				<orion:checkBox name="indEmploiGage"
					rendered="#{affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}"
					disabled="#{affectationAgentHorsPriveFC.formModel.object.codeProcedureIND || affectationAgentHorsPriveFC.formModel.object.codeProcedureRID || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && (affectationAgentHorsPriveFC.formModel.object.codeVarianteB || affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}"
					label="Emploi gagé :" id="emploiGageLie" />
				<orion-async:asyncOnKeyPress
					refresh="agentVacataireSurCreditRemunereLie,libelleImputationBudgetaireLie"/>
				<html:outputText
					rendered="#{!affectationAgentHorsPriveFC.formModel.object.emploiGageRendered}" />
			</html:panelGrid>
			<html:outputText value=" " />

			<%-- Imputation budgetaire --%>
			<html:panelGrid columns="4" id="agentVacataireSurCreditRemunereLie"
				rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}">
				<orion:outputText name="programmeImputationBudgetaire"
					label="Imputation budgetaire :"
					id="programmeImputationBudgetaireLie" />
				<orion:outputText name="actionImputationBudgetaire"
					labelPosition="IGNORED" label="" id="actionImputationBudgetaireLie" />
				<orion:outputText name="compteImputationBudgetaire"
					labelPosition="IGNORED" label="" id="compteImputationBudgetaireLie" />

				<orion:outputText name="libelleImputationBudgetaire"
					labelPosition="IGNORED" label=""
					rendered="#{affectationAgentHorsPriveFC.formModel.object.agentVacataireSurCreditRemunere!='TRUE'}"
					id="libelleImputationBudgetaireLie" />
			</html:panelGrid>
			<%-- Aff. Opérationnelle --%>
			<html:panelGrid columns="3">
				<orion:inputText label="Aff. Opérationnelle :" size="6"
					name="numeroStructureOperationelle" id="numeroStructureOperLie"
					required="true">
					<orion-async:asyncOnKeyPress
						refresh="libelleStructureOperLie,emploiGageRenderedLie,
						codeResidenceAdminLie,libelleResidenceAdminLie,
						agentVacataireSurCreditRemunereLie"/>
					<orion:showPopUpButton url="/faces/commun/aides/structure.jsp"
						width="700" text="" tooltip="Recherche Aff. Opérationnelle"
						height="590" />
				</orion:inputText>
				<orion:outputText name="structureOperationnelle.libelle"
					labelPosition="IGNORED" label="" id="libelleStructureOperLie"
					style="width:280px;" />
			</html:panelGrid>
			<%-- RES_ORG Debut : Nature Affectation et Gestion du poste --%>
			<orion:comboBox controller="natureAffectationOpeSansChangLC"
				id="IdNatureAffectatopLie" cacheable="true" required="true"
				label="Nature de l'affectation :"
				daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.NatureAffectationOperationnelleDAOImpl"
				type="fr.gouv.agriculture.dag.agorha.business.referentiel.NatureAffectationOperationnelle"
				displayProperty="libelle" name="natureAffectation" nullable="true" />
			<%-- RES_ORG Fin--%>

			<%-- Résidence admin. --%>
			<html:panelGrid columns="2">
				<orion:inputText label="Résidence admin. :" size="6"
					name="codeResidenceAdministrative" required="true"
					id="codeResidenceAdminLie">
					<orion-async:asyncOnKeyPress refresh="libelleResidenceAdminLie"/>
					<orion:showPopUpButton
						url="/faces/commun/aides/residenceAdministrative.jsp" width="700"
						text="" tooltip="Recherche Résidence admin." height="700"
						id="residAdminLieGuide" />
				</orion:inputText>
				<orion:outputText name="residenceAdministrative.libelle"
					labelPosition="IGNORED" label="" id="libelleResidenceAdminLie" />
			</html:panelGrid>
			<%-- Remboursement frais chgt résidence --%>
			<orion:checkBox name="remboursementFrais" labelStyle="width:230px"
				label="Remboursement frais chgt résidence :" id="fraisLie" />
			<html:outputText />

			<%-- Motif de mobilité --%>
			<orion:comboBox controller="motifMobiliteHorsAvecChangLC"
				id="motifMobiliteLie" cacheable="true" nullable="true"
				daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.MotifMobiliteDAOImpl"
				type="fr.gouv.agriculture.dag.agorha.business.referentiel.MotifMobilite"
				name="motifMobilite" displayProperty="codeLibelle"
				label="Motif de mobilité :" required="true"
				styleClass="short210ComboBox" />
			<html:outputText />
		</html:panelGrid>
	</html:panelGrid>

	<!-- Gestion Poste -->

	<html:panelGrid
		rendered="#{affectationAgentHorsPriveFC.formModel.object.gestionPosteRendered}">
		<orion:form controllerRef="attributsBudgPosteAffAgentHorsPriveFC"
			type="fr.gouv.agriculture.dag.agorha.business.view.ga.traitementcommun.AttributPosteView"
			container="${container}">
			<html:panelGrid
				rendered="#{affectationAgentHorsPriveFC.formModel.object.attributPosteView.showAffPrinOper}">
				<orion:fieldBox title="Affectation" style="width:630px">
					<html:panelGrid columns="1">
						<orion:outputText
							name="affectationAgentPrin.structure.numeroLibelleStructure"
							label="N° structure :" />

						<orion:outputText
							name="affectationAgentPrin.structure.etablissementPrive.code"
							styleClass="inputProperty agorha-numeric" label="Etablissement :"
							rendered="#{attributsBudgPosteAffAgentHorsPriveFC.formModel.object.affectationAgentPrin.structure.etablissementPrive!=null}" />

						<orion:outputText
							name="affectationAgentPrin.structure.etablissementPublic.code"
							styleClass="inputProperty agorha-numeric" label="Etablissement :"
							rendered="#{attributsBudgPosteAffAgentHorsPriveFC.formModel.object.affectationAgentPrin.structure.etablissementPublic!=null}" />

						<orion:outputText
							name="affectationAgentPrin.residenceAdministrative.libelle"
							styleClass="inputProperty agorha-numeric"
							label="Résidence adm. :" />
					</html:panelGrid>
				</orion:fieldBox>

				<orion:fieldBox title="Poste" style="width:630px">

					<html:panelGrid columns="1">
						<orion:comboBox controller="categServiceHorsAvecChangCBC"
							disabled="false" required="true"
							type="fr.gouv.agriculture.dag.agorha.business.referentiel.CategorieService"
							displayProperty="libelle" name="categorieServicePrinc"
							label="Catégorie de service :" nullable="true"
							daoRef="fr.gouv.agriculture.dag.agorha.dao.referentiel.CategorieServiceDAO">
						</orion:comboBox>
					</html:panelGrid>
				</orion:fieldBox>

				<orion:slaveList
					controllerRef="attributsBudgPosteAffAgentHorsPriveSLC"
					parentProperty="attributPosteView.attributsBudgetairePoste"
					container="affectationAgentHorsPriveFC"
					type="fr.gouv.agriculture.dag.agorha.business.gestionadministrative.AttributBudgetairePoste">
					<orion:box style="width:630px;margin-top:5px;">
						<orion:header>
							<html:outputText value="Attribut(s) budgétaire(s)" />
						</orion:header>
						<orion:panel style="overflow:auto;max-width:630px">
							<orion:table renderSelector="false" style="width:1100px">

								<orion:column style="display:none;" headerStyle="display:none;" />
								<orion:column header="Numéro" headerStyle="width:50px">
									<orion:outputText name="numero" />
								</orion:column>
								<orion:column header="Domaine fonctionnel"
									headerStyle="width:150px">
									<orion:outputText name="attributBudgetaire.libelleMPASA" />
								</orion:column>
								<orion:column header="Centre financier"
									headerStyle="width:125px">
									<orion:outputText
										name="attributBudgetaire.libelleCentreFinancier" />
								</orion:column>
								<orion:column header="Centre de coût" headerStyle="width:125px">
									<orion:outputText name="attributBudgetaire.libelleCentreCout" />
								</orion:column>
								<orion:column header="Activité budgétaire"
									headerStyle="width:140px">
									<orion:outputText
										name="attributBudgetaire.libelleActiviteBudge" />
								</orion:column>
								<orion:column header="Localisation interministérielle"
									headerStyle="width:230px">
									<orion:outputText
										name="attributBudgetaire.libelleLocalisationInterministeriel" />
								</orion:column>
								<orion:column header="Pourcentage de rattachement"
									headerStyle="width:130px">
									<orion:outputText name="pourcentageRattachem" />
								</orion:column>
								<orion:column header="Action" headerStyle="width:140px">
									<orion:button icon="/images/common/action/btn-modify.gif"
										classname="fr.gouv.agriculture.orion.action.navigation.DetailAction"
										tooltip="Détail de l'attribut" id="ModifierLigneAction" />
									<orion:button text="Supprimer" id="SupprimerLigneAction"
										icon="/images/common/action/btn-delete.png"
										classname="fr.gouv.agriculture.dag.agorha.application.commun.action.SupprimerLigneAction"
										tooltip="Supprimer l'attribut" />
								</orion:column>
							</orion:table>
						</orion:panel>
						<orion:footer>
							<%@ include file="/common/pager.jsp"%>
						</orion:footer>
					</orion:box>

					<html:panelGrid cellspacing="5">
						<orion:button id="ajouterLigne"
							text="Ajouter un attribut budgétaire "
							icon="/images/common/action/btn-new.png"
							classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
							tooltip="Ajouter un attribut" />
					</html:panelGrid>
				</orion:slaveList>

				<orion:box style="width:630px;"
					rendered="#{detailAttributsBudgPosteAffAgentHorsPriveSFC.formModel.object!=null}">
					<orion:slaveForm
						controllerRef="detailAttributsBudgPosteAffAgentHorsPriveSFC"
						container="attributsBudgPosteAffAgentHorsPriveSLC"
						type="fr.gouv.agriculture.dag.agorha.business.view.ga.traitementcommun.AttributBudgetairePosteView">

						<html:panelGrid columns="1">

							<html:panelGrid columns="1" cellpadding="0" cellspacing="0">
								<html:outputText styleClass="inputPropertyLabel pre"
									style="width:630px;text-align:left"
									value="Attribut budgétaire : 
(Domaine fonctionnel / Centre financier / Centre de coût / Activité budgétaire / Localisation interministérielle)" />
								<orion:comboBox controller="attributBudgHorsAvecChangCBL"
									name="attributBudgetaire"
									type="fr.gouv.agriculture.dag.agorha.business.referentiel.AttributBudgetaire"
									daoClass="fr.gouv.agriculture.dag.agorha.dao.referentiel.impl.AttributBudgetaireDAOImpl"
									displayProperty="bigLibelle" nullable="true"
									valueStyle="width:450px" required="true"
									style="text-align:left;margin-left:-142px" />
							</html:panelGrid>

							<html:panelGrid columns="2">
								<orion:inputText name="pourcentage"
									label="Pourcentage de rattachement :" size="25" maxLength="20"
									required="true" labelStyle="width:200px;" />
							</html:panelGrid>

							<html:panelGrid columns="2" width="100%" cellspacing="5">
								<orion:button id="validerSaisie"
									icon="/images/common/action/btn-specific-action.png"
									classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
									text="Confirmer la saisie" tooltip="Valider la saisie" />
								<orion:button id="annulerSaisie"
									icon="/images/common/action/btn-gum.png"
									classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
									text="Annuler la saisie" tooltip="Annuler la saisie" />
								<core:verbatim>&nbsp;</core:verbatim>
							</html:panelGrid>
						</html:panelGrid>
					</orion:slaveForm>
				</orion:box>
			</html:panelGrid>

			<orion:toolbar>
				<html:panelGrid columns="2">
					<html:panelGrid
						rendered="#{affectationAgentHorsPriveFC.formModel.object.enregistrerRendered}">
						<orion:saveButton id="EnregDefaultID" />
					</html:panelGrid>
					<html:panelGrid
						rendered="#{affectationAgentHorsPriveFC.formModel.object.annulerRendered}">
						<orion:button
							classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
							id="annuler" icon="/images/common/action/btn-cancel.gif">
							<orion:javascriptConfirmation
								message="Etes-vous certain de vouloir annuler ?" />
						</orion:button>
					</html:panelGrid>
				</html:panelGrid>
			</orion:toolbar>
		</orion:form>
	</html:panelGrid>

	<html:panelGrid columns="3">

		<!-- Affichage du lien "Dernières Affectations" -->
		<html:panelGrid
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienDerniereAffectationRendered && !affectationAgentHorsPriveFC.formModel.object.codeProcedureIND && !(affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && (affectationAgentHorsPriveFC.formModel.object.codeVarianteB || affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}">
			<orion:button id="lienDernieresAffectations"
				text="Dernières Affectations"
				icon="/images/common/action/btn-link.gif"
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction" />
		</html:panelGrid>

		<!-- Affichage du lien "Retour Affectations" -->
		<orion:button text="Retour aux affectations" id="retourAffectationsPr"
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienRetourAffectationRendered}"
			classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
			icon="/images/common/action/btn-link.gif">
			<orion:javascriptConfirmation
				message="Etes-vous sur de vouloir quitter la saisie des attributs budgétaires. Si oui, vos modifications seront perdus. Autrement vous devez enregistrer pour conserver vos modifications" />
		</orion:button>

		<!-- Affichage du lien "Saisie affectations liées à un poste ouvert" -->
		<html:panelGrid
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienLieesPosteOuvertRendered}">
			<orion:button id="lienAffectationsLieesPosteOuvert"
				text="Saisie affectations liées à un poste ouvert"
				icon="/images/common/action/btn-link.gif"
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction" />
		</html:panelGrid>

		<!-- Affichage du lien "Saisie affectations non liées à un poste ouvert" -->
		<html:panelGrid
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienNonLieesPosteOuvertRendered}">
			<orion:button id="lienAffectationsNonLieesPosteOuvert"
				text="Saisie affectations non liées à un poste ouvert"
				icon="/images/common/action/btn-link.gif"
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction" />
		</html:panelGrid>
	</html:panelGrid>
	<html:panelGrid columns="3">
		<html:panelGrid
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienGestionAttributsPosteRendered && !affectationAgentHorsPriveFC.formModel.object.annulerRendered && !affectationAgentHorsPriveFC.formModel.object.codeProcedureIND && !affectationAgentHorsPriveFC.formModel.object.codeProcedureRID && !(affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && (affectationAgentHorsPriveFC.formModel.object.codeVarianteB || affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}">
			<orion:button
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction"
				id="annuler" icon="/images/common/action/btn-cancel.gif">
				<orion:javascriptConfirmation
					message="Etes-vous certain de vouloir annuler ?" />
			</orion:button>
		</html:panelGrid>
		<!-- Affichage du lien "Gestion du poste" -->
		<html:panelGrid style="margin-left:280px;"
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienGestionAttributsPosteRendered && !(affectationAgentHorsPriveFC.formModel.object.lienGestionAttributsPosteRendered && (affectationAgentHorsPriveFC.formModel.object.codeProcedureIND || affectationAgentHorsPriveFC.formModel.object.codeProcedureRID || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && affectationAgentHorsPriveFC.formModel.object.codeVarianteB) || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && affectationAgentHorsPriveFC.formModel.object.codeVarianteD)))}">
			<orion:button id="lienGestionAttributsPoste"
				text="Gestion des Postes et enregistrement"
				icon="/images/common/action/btn-link.gif"
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction" />
		</html:panelGrid>
		<!-- Affichage du lien "Gestion du poste" dans de cas de IND, RID, NEA_b et NEA_d -->
		<html:panelGrid style="margin-left:400px;"
			rendered="#{affectationAgentHorsPriveFC.formModel.object.lienGestionAttributsPosteRendered && (affectationAgentHorsPriveFC.formModel.object.codeProcedureIND || affectationAgentHorsPriveFC.formModel.object.codeProcedureRID || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && affectationAgentHorsPriveFC.formModel.object.codeVarianteB) || (affectationAgentHorsPriveFC.formModel.object.codeProcedureNEA && affectationAgentHorsPriveFC.formModel.object.codeVarianteD))}">
			<orion:button id="lienGestionPosteIndRidNea"
				text="Gestion des Postes" icon="/images/common/action/btn-link.gif"
				classname="fr.gouv.agriculture.dag.agorha.framework.action.AgorhaAction" />
		</html:panelGrid>
	</html:panelGrid>
</orion:form>


