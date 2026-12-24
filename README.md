FS 

<img width="317" height="257" alt="image" src="https://github.com/user-attachments/assets/bb934988-e63c-40b9-93d4-57f2a68cb7e1" />

<img width="312" height="286" alt="image" src="https://github.com/user-attachments/assets/8e117228-4825-4184-b399-1126a260a83f" />

<img width="306" height="335" alt="image" src="https://github.com/user-attachments/assets/cd298ba8-93b8-4f65-b884-9d95c3d94a51" />
<img width="196" height="249" alt="image" src="https://github.com/user-attachments/assets/6c053ffd-472d-477c-989d-dd15714dbc6e" />
<img width="432" height="267" alt="image" src="https://github.com/user-attachments/assets/132e9f6d-79f5-4d1b-a9e3-ef5fafc229b7" />
<img width="404" height="331" alt="image" src="https://github.com/user-attachments/assets/4504da94-fd85-4fbe-a1ea-e7df0af3e4d9" />
<img width="373" height="170" alt="image" src="https://github.com/user-attachments/assets/adc4ff9b-3de8-46b3-8846-ced671a667fe" />
<img width="329" height="298" alt="image" src="https://github.com/user-attachments/assets/c92563d4-07db-4890-aeee-2d560d4f442b" />

DD

<img width="364" height="244" alt="image" src="https://github.com/user-attachments/assets/1d9b5e01-55fb-4592-9945-df28f1cf5569" />
<img width="358" height="339" alt="image" src="https://github.com/user-attachments/assets/3cdc5df5-d0a2-4e27-b2e2-8290278b2c1a" />
<img width="206" height="237" alt="image" src="https://github.com/user-attachments/assets/27aa9fc4-2ccb-4d68-9a5e-80bc034d42fc" />

ENH,INCLUDE, FM - 

ZEXIT_CHECK

<img width="680" height="245" alt="image" src="https://github.com/user-attachments/assets/e31bcf2a-2998-4d68-adae-e70259613acb" />


<img width="938" height="359" alt="image" src="https://github.com/user-attachments/assets/5db79e72-8366-410b-862c-ac01e152c513" />

<img width="543" height="263" alt="image" src="https://github.com/user-attachments/assets/f0be4658-64a0-4910-b0d7-f4154b906d67" />

**Include - ZCOMV_ZXVDBU02_SOAUTO_RLT**
*&---------------------------------------------------------------------*
*& Include          ZCOMV_ZXVDBU02_SOAUTO_RLT
*&---------------------------------------------------------------------*
*FS ID: ZFSE-00085938                                                  *
*DD ID: ZDDE-00085939                                                  *
*----------------------------------------------------------------------*
* Title:Sales order change from D365 to S/4HANA                        *
* Description: This exit include to remove SAP material in order change*
* process for the corresponding for D365 Material to support the       *
* material grayed in VA02 process after PO creation                    *
* This include is triggered from EXIT_SAPLVEDB_002                     *
* in the include ZXVDBU02.                                             *
* Enhancement Implementation: ZCOMV_SO_CHG_D365_IMPL                   *
* Exit FM: ZCOMV_SAPLVEDB_SO_CHG_RLT                                   *
*----------------------------------------------------------------------*
*Change Log:                                                           *
*----------------------------------------------------------------------*
* Init.          Who             Date                 Text             *
* KOPPIKR2     PRIYANKA       08.Oct.2024        Initial version       *
*                                                 CR 1100252318        *
*----------------------------------------------------------------------*

 DATA:lt_fname TYPE fbname,
      lv_value TYPE zexitvalue,
      s_vbak   TYPE vbak.

 FIELD-SYMBOLS:<fs_idoc_control> TYPE edidc.

 CONSTANTS  : lc_reprt  TYPE sobj_name VALUE 'ZCOMV_ZXVDBU02_SOAUTO_RLT',
              lc_const1 TYPE zexitkey  VALUE 'SNDPRN',
              lc_const2 TYPE zexitkey  VALUE 'MESTYP',
              lc_slash  TYPE char1     VALUE '/',
              lc_const3 TYPE zexitkey  VALUE 'VKORG/VTWEG',
              lc_struc  TYPE char30    VALUE '(SAPLVEDB)IDOC_CONTRL'.

*Get the idoc control structure.
 ASSIGN (lc_struc) TO <fs_idoc_control>.

 ls_vbak = CORRESPONDING #( dxvbak ).
**Get the sales details for exit condition.
 lv_value = |{ ls_vbak-vkorg  }| && |{ lc_slash }| && |{ ls_vbak-vtweg }|.

* check user exit key activation
 CALL FUNCTION 'ZEXIT_CHECK'
   EXPORTING
     p_include   = lc_reprt
     p_key1      = lc_const1
     p_key2      = lc_const2
     p_key3      = lc_const3
     p_val1      = <fs_idoc_control>-sndprn
     p_val2      = <fs_idoc_control>-mestyp
     p_val3      = lv_value
   CHANGING
     func_module = lt_fname
   EXCEPTIONS
     not_active  = 1
     OTHERS      = 2.
 IF sy-subrc = 0.
   LOOP AT lt_fname ASSIGNING FIELD-SYMBOL(<lfs_fname>).
     CALL FUNCTION <lfs_fname>
       EXPORTING
         iv_cntrl       = <fs_idoc_control>
         iv_last_dynpro = dlast_dynpro
         dxvbak         = dxvbak
         dyvbak         = dyvbak
         dlast_dynpro   = dlast_dynpro
         dxmescod       = dxmescod
       TABLES
         dxbdcdata      = dxbdcdata
         didoc_data     = didoc_data[]
         dxvbap         = dxvbap
         dyvbap         = dyvbap
         dxvbep         = dxvbep
         divbep         = divbep
         dyvbep         = dyvbep
         dxvbadr        = dxvbadr
         dyvbadr        = dyvbadr
         dxvbpa         = dxvbpa
         dxkomv         = dxkomv
       EXCEPTIONS
         user_error     = 1
         OTHERS         = 2.
     IF sy-subrc <> 0.
       RAISE user_error.
     ENDIF.
   ENDLOOP.
 ENDIF.

**FM - ZCOMV_SAPLVEDB_SO_CHG_RLT**

FUNCTION zcomv_saplvedb_so_chg_rlt.
*"----------------------------------------------------------------------
*"*"Local Interface:
*"  IMPORTING
*"     REFERENCE(IV_CNTRL) TYPE  EDIDC
*"     REFERENCE(IV_LAST_DYNPRO)
*"     VALUE(DXVBAK) OPTIONAL
*"     VALUE(DYVBAK) OPTIONAL
*"     VALUE(DLAST_DYNPRO) OPTIONAL
*"     VALUE(DXMESCOD) TYPE  EDIDC-MESCOD OPTIONAL
*"  TABLES
*"      DXBDCDATA STRUCTURE  BDCDATA OPTIONAL
*"      DIDOC_DATA TYPE  IDOC_DATA OPTIONAL
*"      DXVBAP OPTIONAL
*"      DYVBAP OPTIONAL
*"      DXVBEP OPTIONAL
*"      DIVBEP OPTIONAL
*"      DYVBEP OPTIONAL
*"      DXVBADR OPTIONAL
*"      DYVBADR OPTIONAL
*"      DXVBPA TYPE  TT_VBPAVB OPTIONAL
*"      DXKOMV OPTIONAL
*"----------------------------------------------------------------------
*FS ID: ZFSE-00085938                                                  *
*DD ID: ZDDE-00085939                                                  *
*"---------------------------------------------------------------------*
** Include for the Customer EXIT_SAPLVEDB_002 - ORDCHG                 *
** FM : ZCOMV_SAPLVEDB_SO_CHG_RLT                                      *
**                                                                     *
** This FM triggers from  from  ZCOMV_ZXVDBU02_SOAUTO_RLT              *                                                                 *
** update storage loaction and plant from IDOC segment to sales order  *
** Enhancement Implementation: ZCOMV_SO_CHG_D365_IMPL                  *
**                                                                     *
** This Function will remove SAP material in order change process for  *
** the corresponding for D365 Material to support the material grayed  *
** out in VA02 process after PO creation                               *
**---------------------------------------------------------------------*
** Change Log:                                                         *
**                                                                     *
**  Init.       Who       Date           CR                            *
** KOPPIKR2  Priyanka  17-Oct-2024   1100246941   INITIAL VERSION      *
**---------------------------------------------------------------------*

  DATA:ls_e1edk02 TYPE e1edk02,
       ls_bdcdata TYPE bdcdata.

  CONSTANTS: lc_matnr   TYPE fnam_____4 VALUE 'VBAP-MATNR',
             lc_bsark   TYPE fnam_____4 VALUE 'VBKD-BSARK',
             lc_bstkd_e TYPE fnam_____4 VALUE 'VBKD-BSTKD_E',
             lc_e1edk02 TYPE edilsegtyp VALUE 'E1EDK02',
             lc_044     TYPE edi_qualfo VALUE '044',
             lc_dynpro  TYPE bdc_dynr   VALUE '4002'.

  FIELD-SYMBOLS: <fs_bdcdata_chg> TYPE bdcdata,
                 <fs_didoc_data>  TYPE edidd.

*To control the material grayed out scenario.
  LOOP AT dxbdcdata ASSIGNING <fs_bdcdata_chg> WHERE fnam CS lc_matnr.
    DELETE dxbdcdata INDEX sy-tabix.
  ENDLOOP.

*To handle the customer po in the change process idoc.
  IF iv_last_dynpro = lc_dynpro.

    ASSIGN dxbdcdata[ fnam = lc_bsark ] TO FIELD-SYMBOL(<lfs_bdcdata>).

    IF sy-subrc EQ 0.

      ASSIGN dxbdcdata[ fnam = lc_bstkd_e ] TO FIELD-SYMBOL(<lfs_bstkd_e>).
      IF sy-subrc NE 0.
        LOOP AT didoc_data[] ASSIGNING <fs_didoc_data> WHERE docnum = iv_cntrl-docnum
                                                        AND  segnam = lc_e1edk02.
          ls_e1edk02 = <fs_didoc_data>-sdata.
          IF NOT ls_e1edk02 IS INITIAL.
            IF ls_e1edk02-qualf = lc_044.
              ls_bdcdata-fnam = lc_bstkd_e.
              ls_bdcdata-fval = ls_e1edk02-belnr.
              APPEND ls_bdcdata TO dxbdcdata[].
              CLEAR ls_bdcdata.
            ENDIF.
          ENDIF.
        ENDLOOP.
      ENDIF.
    ENDIF.
  ENDIF.

ENDFUNCTION.

**ZEXIT_CHECK for 2nd FM **

<img width="608" height="221" alt="image" src="https://github.com/user-attachments/assets/2791c26b-2eb7-4e3c-8acb-c8748389c831" />

<img width="508" height="168" alt="image" src="https://github.com/user-attachments/assets/4b1086f6-06e7-46a4-88db-27fb442bf527" />

Include - ZCOMV_MV45AFZZ_TO_VBKD_RLT

*&-----------------------------------------------------------------------*
*& Include          ZCOMV_MV45AFZZ_TO_VBKD_RLT
*&-----------------------------------------------------------------------*
*&-----------------------------------------------------------------------*
*&FS ID: ZFSE-00085938                                                   *
*&DD ID: ZDDE-00085939                                                   *
*&Title:Sales order change from D365 to S/4HANA                          *
*&                                                                       *
*& This include is triggered from USEREXIT_MOVE_FIELD_TO_VBKD            *
*& in standard include MV45AFZZ.                                         *
*& Enhancement Implementation:  ZCOMV_MV45AFZZ_TO_VBKD_RLT               *
*& Exit FM : ZCOMV_MV45AFZZ_MOVEVBKD_RLT                                 *
** This Function will remove SAP material in order change process for    *
** the corresponding for D365 Material to support the material grayed out*
** in VA02 process after PO creation                                     *
*&-----------------------------------------------------------------------*
*&Change Log:                                                            *
*&-----------------------------------------------------------------------*
*& Init.          Who             Date                 Text              *
*& KOPPIKR2     PRIYANKA       08.Oct.2024        Initial version        *
*&                                                 CR 1100252318         *
*&-----------------------------------------------------------------------*

   DATA: lt_fname TYPE fbname.

   CONSTANTS: lc_repid TYPE sobj_name VALUE 'ZCOMV_MV45AFZZ_TO_VBKD_RLT',
              lc_vkorg TYPE zexitkey  VALUE 'VKORG',
              lc_vtweg TYPE zexitkey  VALUE 'VTWEG',
              lc_vkbur TYPE zexitkey  VALUE 'VKBUR'.

   CALL FUNCTION 'ZEXIT_CHECK'
     EXPORTING
       p_include   = lc_repid
       p_key1      = lc_vkorg
       p_key2      = lc_vtweg
       p_key3      = lc_vkbur
       p_val1      = vbak-vkorg
       p_val2      = vbak-vtweg
       p_val3      = vbak-vkbur
     CHANGING
       func_module = lt_fname
     EXCEPTIONS
       not_active  = 1
       OTHERS      = 2.
   IF sy-subrc = 0.
     LOOP AT lt_fname ASSIGNING FIELD-SYMBOL(<lfs_fname>).
       CALL FUNCTION <lfs_fname>
         EXPORTING
           in_vbak   = vbak
           in_vbap   = vbap
           in_vbkd   = vbkd
           in_vbep   = vbep
           in_vbuk   = vbuk
           in_vbup   = vbup
           in_yvbak  = yvbak
           in_xvbap  = xvbap
           in_t180   = t180
         IMPORTING
           out_vbak  = vbak
           out_vbap  = vbap
           out_vbkd  = vbkd
           out_vbep  = vbep
           out_vbuk  = vbuk
           out_vbup  = vbup
           out_yvbak = yvbak
           out_xvbap = xvbap
         TABLES
           t_xvbap   = xvbap[]
           t_xvbfa   = xvbfa[]
           t_xvbkd   = xvbkd[]
           t_xvbep   = xvbep[]
           t_xvbuk   = xvbuk[]
           t_xvbup   = xvbup[]
           t_xvbpa   = xvbpa[]
           t_yvbap   = yvbap[]
           t_yvbfa   = yvbfa[]
           t_yvbkd   = yvbkd[]
           t_yvbep   = yvbep[]
           t_yvbuk   = yvbuk[]
           t_yvbup   = yvbup[]
           t_cvbap   = cvbap[]
           t_cvbfa   = cvbfa[]
           t_cvbkd   = cvbkd[]
           t_cvbep   = cvbep[]
           t_cvbup   = cvbup[]
           t_vvbap   = vvbap[]
         CHANGING
           c_vbkd    = vbkd.

     ENDLOOP.
   ENDIF.

**   FM - ZCOMV_MV45AFZZ_MOVEVBKD_RLT**

FUNCTION zcomv_mv45afzz_movevbkd_rlt.
*"----------------------------------------------------------------------
*"*"Local Interface:
*"  IMPORTING
*"     REFERENCE(IN_VBAK) TYPE  VBAK OPTIONAL
*"     REFERENCE(IN_VBAP) TYPE  VBAP OPTIONAL
*"     REFERENCE(IN_VBKD) TYPE  VBKD OPTIONAL
*"     REFERENCE(IN_VBEP) TYPE  VBEP OPTIONAL
*"     REFERENCE(IN_VBUK) TYPE  VBUK OPTIONAL
*"     REFERENCE(IN_VBUP) TYPE  VBUP OPTIONAL
*"     REFERENCE(IN_YVBAK) TYPE  VBAK OPTIONAL
*"     REFERENCE(IN_XVBAP) TYPE  VBAPVB OPTIONAL
*"     REFERENCE(IN_T180) TYPE  T180 OPTIONAL
*"  EXPORTING
*"     REFERENCE(OUT_VBAK) TYPE  VBAK
*"     REFERENCE(OUT_VBAP) TYPE  VBAP
*"     REFERENCE(OUT_VBKD) TYPE  VBKD
*"     REFERENCE(OUT_VBEP) TYPE  VBEP
*"     REFERENCE(OUT_VBUK) TYPE  VBUK
*"     REFERENCE(OUT_VBUP) TYPE  VBUP
*"     REFERENCE(OUT_YVBAK) TYPE  VBAK
*"     REFERENCE(OUT_XVBAP) TYPE  VBAPVB
*"  TABLES
*"      T_XVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_XVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_XVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_XVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_XVBUK STRUCTURE  VBUKVB OPTIONAL
*"      T_XVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_XVBPA STRUCTURE  VBPAVB OPTIONAL
*"      T_YVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_YVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_YVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_YVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_YVBUK STRUCTURE  VBUKVB OPTIONAL
*"      T_YVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_CVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_CVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_CVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_CVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_CVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_VVBAP STRUCTURE  VBAPVB OPTIONAL
*"  CHANGING
*"     REFERENCE(C_VBKD) TYPE  VBKD
*"----------------------------------------------------------------------
*"*"Local Interface:
*"  IMPORTING
*"     REFERENCE(IN_VBAK) TYPE  VBAK OPTIONAL
*"     REFERENCE(IN_VBAP) TYPE  VBAP OPTIONAL
*"     REFERENCE(IN_VBKD) TYPE  VBKD OPTIONAL
*"     REFERENCE(IN_VBEP) TYPE  VBEP OPTIONAL
*"     REFERENCE(IN_VBUK) TYPE  VBUK OPTIONAL
*"     REFERENCE(IN_VBUP) TYPE  VBUP OPTIONAL
*"     REFERENCE(IN_YVBAK) TYPE  VBAK OPTIONAL
*"     REFERENCE(IN_XVBAP) TYPE  VBAPVB OPTIONAL
*"     REFERENCE(IN_T180) TYPE  T180 OPTIONAL
*"  EXPORTING
*"     REFERENCE(OUT_VBAK) TYPE  VBAK
*"     REFERENCE(OUT_VBAP) TYPE  VBAP
*"     REFERENCE(OUT_VBKD) TYPE  VBKD
*"     REFERENCE(OUT_VBEP) TYPE  VBEP
*"     REFERENCE(OUT_VBUK) TYPE  VBUK
*"     REFERENCE(OUT_VBUP) TYPE  VBUP
*"     REFERENCE(OUT_YVBAK) TYPE  VBAK
*"     REFERENCE(OUT_XVBAP) TYPE  VBAPVB
*"  TABLES
*"      T_XVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_XVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_XVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_XVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_XVBUK STRUCTURE  VBUKVB OPTIONAL
*"      T_XVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_XVBPA STRUCTURE  VBPAVB OPTIONAL
*"      T_YVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_YVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_YVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_YVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_YVBUK STRUCTURE  VBUKVB OPTIONAL
*"      T_YVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_CVBAP STRUCTURE  VBAPVB OPTIONAL
*"      T_CVBFA STRUCTURE  VBFAVB OPTIONAL
*"      T_CVBKD STRUCTURE  VBKDVB OPTIONAL
*"      T_CVBEP STRUCTURE  VBEPVB OPTIONAL
*"      T_CVBUP STRUCTURE  VBUPVB OPTIONAL
*"      T_VVBAP STRUCTURE  VBAPVB OPTIONAL
*"  CHANGING
*"     REFERENCE(C_VBKD) TYPE  VBKD
*&---------------------------------------------------------------------*
*FS ID: ZFSE-00085938                                                  *
*DD ID: ZDDE-00085939                                                  *
**                                                                     *
** FM :ZCOMV_MV45AFZZ_MOVEVBKD_RLT                                     *
** This FM triggers from  from  ZCOMV_MV45AFZZ_TO_VBKD_RLT             *                                                                 *
** USEREXIT_MOVE_FIELD_TO_VBKD in standard program MV45AFZZ.           *
** Include: ZCOMV_MV45AFZZ_TO_VBKD_RLT                                 *
** Enhancement Implementation: ZCOMV_MV45AFZZ_TO_VBKD_RLT              *
**                                                                     *
** This Function will remove SAP material in order change process for  *
** the corresponding for D365 Material to support the material grayed  *
** out in VA02 process after PO creation                               *
**---------------------------------------------------------------------*
*Change Log:                                                           *
*--------------------------------------------------------------------- *
* Init.         Who             Date           Initial version         *
* KOPPIKR2    PRIYANKA      08.Oct.2024            CR 1100252318       *
*----------------------------------------------------------------------*

  DATA: lv_fkdat  TYPE fkdat.

  CONSTANTS: lc_fkdat TYPE char8    VALUE 'LV_FKDAT',
             lc_va01  TYPE sy-tcode VALUE 'VA01',
             lc_va02  TYPE sy-tcode VALUE 'VA02'.

* To udapte the billing date in VBKD-FKDAT for sale order create/change
  IF sy-tcode EQ lc_va01 OR sy-tcode EQ lc_va02.
    "THIS IMPORT STATEMENT IMPORTING THE BILLING DATE FROM
    "FM ZCOMV_SO_CHANGE_D365.
    CLEAR:lv_fkdat.
    IMPORT lv_fkdat TO lv_fkdat  FROM MEMORY ID lc_fkdat.
    IF NOT lv_fkdat IS INITIAL.
      c_vbkd-fkdat = lv_fkdat.
    ENDIF.
  ENDIF.
ENDFUNCTION.

ZEXIT_CHECK for 3rd FM 

<img width="641" height="233" alt="image" src="https://github.com/user-attachments/assets/f0835b60-ca7f-4e01-a493-5e7ce917f457" />
<img width="643" height="381" alt="image" src="https://github.com/user-attachments/assets/fe88471e-52aa-4ac2-a2fa-51fd762b843d" />

**Include - ZCOMV_ZXVDBU01_SOAUTO_RLT**

*&---------------------------------------------------------------------*
*& Include          ZCOMV_ZXVDBU01_SOAUTO_RLT
*&---------------------------------------------------------------------*
*----------------------------------------------------------------------*
*FS ID: ZFSE-00085938                                                  *
*DD ID: ZDDE-00085939                                                  *
*----------------------------------------------------------------------*
* Title:Sales order change from D365 to S/4HANA                        *
*                                                                      *
* Exit Include: ZCOMV_ZXVDBU01_SOAUTO_RLT                              *
* Function Module : ZCOMV_SO_CHANGE_D365                               *
*                                                                      *
* Called via Customer Exit EXIT_SAPLVEDB_001 --> ZXVDBU01              *
*  The structure of the parameter are copied from standard program     *
*                                                                      *
* This include will determine the SAP material for the corresponding   *
* D365 Material. Also it will pass the sales order header detail to    *
* VBAK structure from the custom table                                 *
* It will Update Requested Delivery date with Injection date           *
* send the Injection date to SAP billing date in the SO header during  *
* change Idoc processing from D365                                     *
*----------------------------------------------------------------------*
*Change Log:                                                           *
*----------------------------------------------------------------------*
* Init.          Who             Date                 Text             *
* KOPPIKR2     PRIYANKA       08.Oct.2024        Initial version       *
*                                                 CR 1100252318        *
*----------------------------------------------------------------------*
** Data Declarations.
DATA: lt_funcm     TYPE fbname,
      lv_ordtype   TYPE zcomv_aordtyp,
      lv_ctryid    TYPE zcomv_creg,
      ls_e1edk14   TYPE e1edk14,
      lv_idocnum   TYPE edi_docnum,
      lt_callstack TYPE abap_callstack,
      lt_idoc_data TYPE STANDARD TABLE OF edidd.

CONSTANTS: lc_repid       TYPE sobj_name  VALUE 'ZCOMV_ZXVDBU01_SOAUTO_RLT',
           lc_sndprn      TYPE zexitkey   VALUE 'SNDPRN',
           lc_ordtyp      TYPE zexitkey   VALUE 'ORDTYP',
           lc_country_reg TYPE zexitkey   VALUE 'CNTRYREG',
           lc_012         TYPE edi_qualfo VALUE '012',
           lc_000         TYPE edi_qualfo VALUE '000',
           lc_e1edk14     TYPE edilsegtyp VALUE 'E1EDK14',
           lc_saplvedb    TYPE syrepid    VALUE 'SAPLVEDB',
           lc_idoc_data   TYPE syrepid    VALUE '(SAPLVEDB)IDOC_DATA[]'.

* Local Field-Symbols Declaration
FIELD-SYMBOLS : <lfs_idoc_data> TYPE ANY TABLE.

IF lv_idocnum IS INITIAL. "First time run…. Save it for buffer control
  lv_idocnum = segment-docnum.
ELSE.
  IF lv_idocnum <> segment-docnum.
    CLEAR: lv_ordtype, lv_ctryid.
    lv_idocnum = segment-docnum.   "assign new idoc number
  ENDIF.
ENDIF.

CALL FUNCTION 'SYSTEM_CALLSTACK'
  IMPORTING
    callstack = lt_callstack.

IF line_exists( lt_callstack[ mainprogram = lc_saplvedb ] ).

  ASSIGN (lc_idoc_data) TO <lfs_idoc_data>.

  IF <lfs_idoc_data> IS ASSIGNED.
    lt_idoc_data[] = <lfs_idoc_data>.
* Look for Order type and country code in Idoc data from D365
    LOOP AT lt_idoc_data ASSIGNING FIELD-SYMBOL(<lfs_idocdata>)
                                          WHERE segnam = lc_e1edk14 .
      ls_e1edk14 = <lfs_idocdata>-sdata.
      IF ls_e1edk14-qualf = lc_012.
        lv_ordtype  =  ls_e1edk14-orgid.
        lv_ordtype = to_upper( lv_ordtype ).
      ENDIF.

      IF ls_e1edk14-qualf = lc_000.
        lv_ctryid  =  ls_e1edk14-orgid.
        lv_ctryid = to_upper( lv_ctryid ).
      ENDIF.
    ENDLOOP.
  ENDIF.
ENDIF.

CLEAR lt_funcm.
CALL FUNCTION 'ZEXIT_CHECK'
  EXPORTING
    p_include   = lc_repid
    p_key1      = lc_sndprn
    p_key2      = lc_country_reg
    p_key3      = lc_ordtyp
    p_val1      = contrl-sndprn
    p_val2      = lv_ctryid
    p_val3      = lv_ordtype
  CHANGING
    func_module = lt_funcm
  EXCEPTIONS
    not_active  = 1
    OTHERS      = 2.
IF sy-subrc EQ 0.
  LOOP AT lt_funcm ASSIGNING FIELD-SYMBOL(<lfs_funcm>).
    CALL FUNCTION <lfs_funcm>
      EXPORTING
        segment     = segment
        dxmescod    = dxmescod
        contrl      = contrl
        im_ordtype  = lv_ordtype
        im_cntryreg = lv_ctryid
      TABLES
        dxvbap      = dxvbap
        divbep      = divbep
        dxvbadr     = dxvbadr
        dxvbpa      = dxvbpa
        dd_flag_p   = dd_flag_p
        dxkomv      = dxkomv
        dxbdcdata   = dxbdcdata
      CHANGING
        dxvbak      = dxvbak
        dd_flag_k   = dd_flag_k.
  ENDLOOP.
ENDIF.

**FM - ZCOMV_SO_CHANGE_D365**

FUNCTION zcomv_so_change_d365.
*"----------------------------------------------------------------------
*"*"Local Interface:
*"  IMPORTING
*"     REFERENCE(SEGMENT) LIKE  EDIDD STRUCTURE  EDIDD OPTIONAL
*"     REFERENCE(DXMESCOD) LIKE  EDIDC-MESCOD OPTIONAL
*"     REFERENCE(CONTRL) LIKE  EDIDC STRUCTURE  EDIDC OPTIONAL
*"     REFERENCE(IM_ORDTYPE) TYPE  ZCOMV_AORDTYP OPTIONAL
*"     REFERENCE(IM_CNTRYREG) TYPE  ZCOMV_CREG OPTIONAL
*"  TABLES
*"      DXVBAP OPTIONAL
*"      DIVBEP OPTIONAL
*"      DXVBADR OPTIONAL
*"      DXVBPA STRUCTURE  VBPAVB OPTIONAL
*"      DD_FLAG_P OPTIONAL
*"      DXKOMV OPTIONAL
*"      DXBDCDATA STRUCTURE  BDCDATA OPTIONAL
*"  CHANGING
*"     REFERENCE(DXVBAK) OPTIONAL
*"     REFERENCE(DD_FLAG_K) OPTIONAL
*"----------------------------------------------------------------------
*FS ID: ZFSE-00085938                                                  *
*DD ID: ZDDE-00085939                                                  *
*----------------------------------------------------------------------*
* Title:Sales order change from D365 to S/4HANA                        *
*                                                                      *
* Exit Include: ZCOMV_ZXVDBU01_SOAUTO_RLT                              *
* Function Module : ZCOMV_SO_CHANGE_D365                               *
*                                                                      *
* Called via Customer Exit EXIT_SAPLVEDB_001 --> ZXVDBU01              *
*  The structure of the parameter are copied from standard program     *
*                                                                      *
* This include will determine the SAP material for the corresponding   *
* D365 Material. Also it will pass the sales order header detail to    *
* VBAK structure from the custom table                                 *
* It will Update Requested Delivery date with Injection date           *
* send the Injection date to SAP billing date in the SO header during  *
* change Idoc processing from D365                                     *
*----------------------------------------------------------------------*
*Change Log:                                                           *
*----------------------------------------------------------------------*
* Init.          Who             Date                 Text             *
* KOPPIKR2     PRIYANKA       08.Oct.2024        Initial version       *
*                                                 CR 1100252318        *
* ADDANVA1     VAMSIA         10.Dec.2026        CR 1100299709         *
*                                                SO Change for customer*
*                                                cancellation in SD    *
*                                                scenario              *
*----------------------------------------------------------------------*

*-- internal table to set the dynpro flags for the header dynpros -----*
*-- this structure is relevant to send the header dynpros -------------*
  TYPES: BEGIN OF lty_flag_k,
           eins   TYPE char1,
           kkau   TYPE char1,
           uer2   TYPE char1,
           kbes   TYPE char1,
           pbes   TYPE char1,
           pkau   TYPE char1,
           pein   TYPE char1,
           eid1   TYPE char1,
           eian   TYPE char1,
           kparag TYPE char1,
           psdeag TYPE char1,
           kparlf TYPE char1,
           psdelf TYPE char1,
           kparwe TYPE char1,
           psdewe TYPE char1,
           kparre TYPE char1,
           psdere TYPE char1,
           kparrg TYPE char1,
           psderg TYPE char1,
           kparsp TYPE char1,
           psdesp TYPE char1,
           kparzz TYPE char1,
           psdezz TYPE char1,
           rang   TYPE char1,
           rkon   TYPE char1,
           kde1   TYPE char1,
           kde2   TYPE char1,
           kkon   TYPE char1,
           uer1   TYPE char1,
           kde3   TYPE char1,
           kgru   TYPE char1,
           krpl   TYPE char1,
           kzku   TYPE char1,
         END OF lty_flag_k.

  DATA: BEGIN OF ls_vbak.
          INCLUDE TYPE vbak.
  DATA:   fkdat TYPE vbkd-fkdat.
  DATA: END OF ls_vbak.

  DATA: ls_e1edk03   TYPE e1edk03,
        ls_e1edk14   TYPE e1edk14,
        ls_e1edk02   TYPE e1edk02,
        ls_e1edka1   TYPE e1edka1,
        lv_fkdat     TYPE fkdat,
        ls_flag_k    TYPE lty_flag_k,
        lv_no_of_day TYPE dlydy,
        lv_ketdat    TYPE begda.

  CONSTANTS:lc_eledk03 TYPE edilsegtyp  VALUE 'E1EDK03',
            lc_e1edk02 TYPE edisegdef   VALUE 'E1EDK02',
            lc_e1edka1 TYPE edisegdef   VALUE 'E1EDKA1',
            lc_e1edk14 TYPE edilsegtyp  VALUE 'E1EDK14',
            lc_002     TYPE edi_iddat   VALUE '002',
            lc_012     TYPE edi_qualfo  VALUE '012',
            lc_001     TYPE edi_qualfo  VALUE '001',
            lc_ag      TYPE edi_qualfo  VALUE 'AG',
            lc_000     TYPE edi_qualfo  VALUE '000',
            lc_positve TYPE split       VALUE '+',
            lc_fkdat   TYPE char8       VALUE 'LV_FKDAT',
            lc_months  TYPE dlymo       VALUE '00',
            lc_year    TYPE dlyyr       VALUE '00',
            lc_repid   TYPE repid       VALUE 'ZCOMV_SO_CHANGE_D365'.

*Get Zcomv_param_getc data*--Get constants from zconstants
  SELECT prog_name,parameter_id,counter,value
  FROM zcomv_param_gtec
  INTO TABLE @DATA(lt_param_gtec)
  WHERE prog_name = @lc_repid
  ORDER BY PRIMARY KEY.
  IF sy-subrc = 0.
    SORT lt_param_gtec BY parameter_id.
  ENDIF.

  CASE  segment-segnam.
    WHEN lc_e1edk14. "Document Header Organizational Data
      ls_e1edk14 = segment-sdata.

      IF im_ordtype IS NOT INITIAL
        AND im_cntryreg IS NOT INITIAL
        AND ( ls_e1edk14-qualf = lc_012
        OR ls_e1edk14-qualf = lc_000 ).
*Fetching Order Type for MTO RLT Sales order Table
        SELECT SINGLE *
          INTO @DATA(ls_adacap)
          FROM zcomv_adacap_so
          WHERE zcounregid EQ @im_cntryreg
          AND zordertyp EQ @im_ordtype.

        IF sy-subrc EQ 0.
          ls_vbak = CORRESPONDING #( dxvbak ).
          ls_flag_k = CORRESPONDING #( dd_flag_k ).
          IF ls_adacap-bsark IS NOT INITIAL.
            ls_vbak-bsark = ls_adacap-bsark .
* Filling Customer Purchage Order Type
            PERFORM idoc_move IN PROGRAM saplveda
            USING ls_vbak-bsark ls_vbak-bsark ls_flag_k-kbes.
          ENDIF.
* Filling Sales Org Elements in SO
          ls_vbak-auart = ls_adacap-auart .
          ls_vbak-vkorg = ls_adacap-vkorg.
          ls_vbak-vtweg = ls_adacap-vtweg.
          ls_vbak-spart = ls_adacap-spart.
          ls_vbak-augru = ls_adacap-augru.
          dxvbak = CORRESPONDING #( ls_vbak ).
          dd_flag_k = CORRESPONDING #( ls_flag_k ).
        ENDIF.
      ENDIF.

    WHEN lc_eledk03. "Document header date segment
      ls_e1edk03 = segment-sdata.
      IF ls_e1edk03-iddat = lc_002.
        ls_vbak = CORRESPONDING #( dxvbak ).
        ls_vbak-vdatu = ls_e1edk03-datum.
        dxvbak = CORRESPONDING #( ls_vbak ).
* Export Requested Delivery Date to udpate KETDAT
        lv_fkdat = ls_vbak-vdatu.
*THIS EXPORT STATEMENT EXPORTING THE Requested Delivery Date to
*FM ZCOMV_MV45AFZZ_MOVEVBKD_RLT
        EXPORT lv_fkdat FROM lv_fkdat TO MEMORY ID lc_fkdat.
      ENDIF.

    WHEN lc_e1edk02.
      ls_e1edk02 = segment-sdata.
      IF ls_e1edk02-qualf = lc_001.
        SELECT a~bstnk,b~vbeln,b~matnr,c~prdha FROM vbak AS a
              INNER JOIN vbap AS b
              ON b~vbeln = a~vbeln
              AND a~bstnk = @ls_e1edk02-belnr
              INNER JOIN mara AS c ON
              c~matnr = b~matnr
              INTO @DATA(ls_mara)
              UP TO 1 ROWS ORDER BY c~matnr.
        ENDSELECT.
        ls_vbak = CORRESPONDING #( dxvbak ).
        IF ls_mara IS NOT INITIAL.
          DATA(lv_prdha) =  ls_mara-prdha+8(4).
          DATA(lv_param_gtec) = VALUE #( lt_param_gtec[ parameter_id = lv_prdha ]-value OPTIONAL ).
          IF sy-subrc = 0 AND lv_param_gtec IS NOT INITIAL.
            CLEAR: lv_fkdat.
            lv_no_of_day = lv_param_gtec.
            IMPORT lv_fkdat  TO lv_fkdat  FROM MEMORY ID lc_fkdat.
            lv_ketdat = lv_fkdat.
*--Billing date determination
            CALL FUNCTION 'RP_CALC_DATE_IN_INTERVAL'
              EXPORTING
                date      = lv_ketdat
                days      = lv_no_of_day
                months    = lc_months
                signum    = lc_positve
                years     = lc_year
              IMPORTING
                calc_date = lv_fkdat.
*THIS EXPORT STATEMENT EXPORTING THE BILLING DATE by +1 based on param_ztec entry
*FM ZCOMV_MV45AFZZ_MOVEVBKD_RLT
            EXPORT lv_fkdat FROM lv_fkdat TO MEMORY ID lc_fkdat.
          ENDIF.
        ENDIF.
      ENDIF.
    WHEN lc_e1edka1.
      ls_e1edka1 = segment-sdata.
      IF ls_e1edka1-parvw = lc_ag.
      ls_vbak = CORRESPONDING #( dxvbak ).
*Get the Primary SD from the KNA1
        SELECT SINGLE zzprisdbp FROM kna1 INTO @DATA(lv_prisd) WHERE kunnr = @ls_vbak-kunnr.
          IF sy-subrc EQ 0 AND NOT lv_prisd IS INITIAL.
            DATA(lv_input)  = |{ lv_prisd ALPHA = IN }|.
            ls_vbak-kunnr = lv_input.
            dxvbak = CORRESPONDING #( ls_vbak ).
            ls_flag_k = CORRESPONDING #( dd_flag_k ).
            ls_flag_k-kbes = abap_true.
            dd_flag_k = CORRESPONDING #( ls_flag_k ).
          ENDIF.
      ENDIF.
  ENDCASE.
ENDFUNCTION.

**Partner profile**

<img width="950" height="455" alt="image" src="https://github.com/user-attachments/assets/16893e32-7dd5-4683-95f2-4924797c9888" />

<img width="662" height="451" alt="image" src="https://github.com/user-attachments/assets/6e71da0a-67cf-48f7-88a9-f47250adf0c1" />

<img width="622" height="410" alt="image" src="https://github.com/user-attachments/assets/8bb3b93a-ee95-4d77-96cd-472037f441e3" />

<img width="600" height="410" alt="image" src="https://github.com/user-attachments/assets/e41b6335-25e5-47c1-aafd-3794dd1dc34f" />




